# Resultados JaCoCo y PIT

## Cobertura de código (JaCoCo)

Ejecutado con `mvn clean verify`.

| Paquete | Instrucciones | Branches | Líneas | Métodos | Clases |
|---|---|---|---|---|---|
| `edu.unisabana.tyvs.domain.model` | 100% | n/a | 21/21 | 8/8 | 3/3 |
| `edu.unisabana.tyvs.domain.service` | 100% | 100% | 16/16 | 2/2 | 1/1 |
| **Total** | **100%** (0 de 148) | **100%** (0 de 14) | 37/37 | 10/10 | 4/4 |

> `n/a` en branches de `domain.model` porque esas clases (`Person`,
> `Gender`, `RegisterResult`) no tienen lógica condicional propia —
> son modelos de datos simples.
<img width="1455" height="372" alt="Captura de pantalla 2026-09-03 234923" src="https://github.com/user-attachments/assets/ae272c37-86a0-40a3-8b79-f6a8ed9cb440" />

### Evolución de la cobertura durante el desarrollo

La cobertura no llegó a 100% de una sola vez:

1. Al completar las 6 iteraciones TDD sobre `Registry`, la cobertura
   era del **95%** total (`domain.service` ya en 100%, pero
   `domain.model` en 93% — 2 instrucciones sin cubrir).
2. PIT (ver abajo) señaló exactamente cuáles: `Person.getName()` y
   `Person.getGender()`, porque ninguna regla de negocio de `Registry`
   consulta esos dos atributos.
3. Se agregó `PersonTest.java` con 2 pruebas dirigidas a esos getters,
   llevando la cobertura total a **100%**.

Esto ilustra un patrón útil: JaCoCo dice *qué* líneas no se ejecutan;
PIT ayuda a decidir *si vale la pena* cubrirlas, mostrando si esas
líneas realmente participan en el comportamiento observable del
sistema.

---

## Pruebas de mutación (PIT)

Ejecutado con:

mvn test-compile org.pitest:pitest-maven:mutationCoverage


| Métrica | Resultado |
|---|---|
| Cobertura de líneas (clases mutadas) | 28/28 (100%) |
| Mutaciones generadas | 24 |
| Mutaciones eliminadas (killed) | 24 (100%) |
| Test strength | 100% |
| Pruebas ejecutadas | 42 (1.75 pruebas por mutación) |

<img width="1245" height="536" alt="image" src="https://github.com/user-attachments/assets/8acbbf47-1682-4326-8425-52f20f1f6fb0" />

### Mutante sobreviviente encontrado (antes de la corrección)

Antes de agregar `PersonTest.java`, PIT reportaba 2 mutantes con
`NO_COVERAGE` en `Person.java`:

| Línea | Mutación | Estado original |
|---|---|---|
| 19 (`getName()`) | Reemplaza el valor devuelto por `""` | `NO_COVERAGE` |
| 31 (`getGender()`) | Reemplaza el valor devuelto por `null` | `NO_COVERAGE` |

**Análisis:** ambos mutantes sobrevivían porque `name` y `gender` son
atributos puramente descriptivos — ninguna de las 7 reglas de negocio
en `Registry.registerVoter()` los consulta (las reglas solo usan
`id`, `age` y `alive`). Es decir, el código de esos getters se
ejecutaba (por eso JaCoCo los marcaba con menos cobertura, pero no
como código muerto), pero ningún assert verificaba el valor que
devolvían.

**Decisión:** se agregó `PersonTest.java` con dos pruebas directas
sobre `getName()` y `getGender()`. Después de esto, PIT confirmó
**100% de mutación** — los 24 mutantes generados fueron eliminados.

<img width="1496" height="748" alt="image" src="https://github.com/user-attachments/assets/2bf29a40-868e-4ca3-a498-0593a71fa673" />

### Mutadores activos verificados

`Registry` (la clase con la lógica de negocio) fue puesta a prueba
contra estos tipos de mutación, todos con 100% de eliminación:

- `ConditionalsBoundaryMutator` (cambia `<` por `<=`, etc.) — 4/4
- `NegateConditionalsMutator` (invierte condiciones) — 7/7
- `PrimitiveReturnsMutator`, `BooleanTrueReturnValsMutator`,
  `BooleanFalseReturnValsMutator` — 4/4

Esto confirma que los valores límite documentados en [[Clases de
Equivalencia y Valores Límite]] (edad 17/18, 120/121, id 0/-5) no son
solo pruebas que pasan — son pruebas que **fallarían** si alguien
cambiara por error un `<` por un `<=`, o invirtiera una condición.

---

## Contraejemplo reducido (shrinking) — jqwik

Para verificar que el shrinking de jqwik funciona como se espera, se
desactivó temporalmente la regla R5 en `Registry` (se comentó el
bloque `if (p.getAge() < LEGAL_AGE) return UNDERAGE;`) y se corrió
`RegistryPropertiesTest`.

La propiedad `todoMenorDeEdadEsRechazado` falló, como se esperaba:

```
org.opentest4j.AssertionFailedError:
expected: UNDERAGE but was: VALID

Original Sample
----------------
arg0: 55
arg1: 1
arg2: FEMALE

Shrunk Sample (3 steps)
------------------------
arg0: 1
arg1: 0
arg2: MALE
```


**Análisis:** jqwik generó primero un caso aleatorio "cómodo"
(`id=55, edad=1, género=FEMALE`) que ya rompía la propiedad, pero en
3 pasos de shrinking lo redujo al caso más simple posible:
`id=1, edad=0, género=MALE`.

La versión reducida es más útil que la original por dos razones:

1. **Aísla la variable relevante.** El caso original sugiere que el
   problema podría depender del nombre, el id=55 o el género FEMALE;
   el caso reducido deja claro que ninguno de esos detalles importa —
   solo la edad. `id=1` y `género=MALE` son los valores "más neutros"
   posibles del dominio, así que la atención del lector va directo a
   `edad=0`.
2. **Usa el valor límite del dominio, no un valor arbitrario.**
   `edad=0` es el extremo inferior de la partición "menor de edad"
   (ver [[Clases de Equivalencia y Valores Límite]]), el punto más
   probable para un error de frontera — mucho más informativo que
   depurar por qué falló con `edad=1`.

Después de este experimento se revirtió el cambio (se restauró la
regla R5 en `Registry.java`) y se confirmó que las 21 pruebas volvían
a pasar (`Tests run: 21, Failures: 0`).