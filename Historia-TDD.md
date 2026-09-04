# Historia TDD

Este proyecto partía con 2 iteraciones ya resueltas por el profesor
(persona nula → `INVALID`, persona muerta → `DEAD`). A partir de ahí,
se desarrollaron 4 ciclos completos de TDD (Rojo → Verde → Refactor)
para las reglas R2, R4, R5 y R6.

---

## Iteración 3 — Id inválido (R2)

**🔴 RED**

Se escribieron dos pruebas que fallan porque `Registry` todavía
aceptaba cualquier id:

```java
@Test
@DisplayName("Given id = 0, When registro, Then INVALID")
void shouldRejectWhenIdIsZero() {
    Person person = new Person("Juan", 0, 25, Gender.MALE, true);
    RegisterResult result = registry.registerVoter(person);
    assertEquals(RegisterResult.INVALID, result);
}

@Test
@DisplayName("Given id negativo, When registro, Then INVALID")
void shouldRejectWhenIdIsNegative() {
    Person person = new Person("Juan", -5, 25, Gender.MALE, true);
    RegisterResult result = registry.registerVoter(person);
    assertEquals(RegisterResult.INVALID, result);
}
```

Resultado: `Tests run: 8, Failures: 2` — `expected: <INVALID> but was: <VALID>`.

**🟢 GREEN**

Implementación mínima para pasar:

```java
if (p.getId() <= 0) {
    return RegisterResult.INVALID;
}
```

Resultado: `Tests run: 8, Failures: 0`.

**♻️ REFACTOR**

Sin cambios estructurales — con una sola condición nueva no había
duplicación que extraer todavía. Un refactor "vacío" es una respuesta
válida del ciclo.

---

## Iteración 4 — Edad fuera de rango biológico (R4)

**🔴 RED**

```java
@Test
@DisplayName("Given edad = -1, When registro, Then INVALID_AGE")
void shouldRejectNegativeAge() { ... }

@Test
@DisplayName("Given edad = 121, When registro, Then INVALID_AGE")
void shouldRejectInvalidAgeOver120() { ... }

@Test
@DisplayName("Given edad = 120 (borde superior valido), When registro, Then VALID")
void shouldAcceptMaxAge120() { ... }
```

Resultado: `Tests run: 11, Failures: 2` (la de edad 120 ya pasaba, por
coincidencia, con el código anterior).

**🟢 GREEN**

```java
static final int MIN_AGE = 0;
static final int MAX_AGE = 120;
...
if (p.getAge() < MIN_AGE || p.getAge() > MAX_AGE) {
    return RegisterResult.INVALID_AGE;
}
```

Resultado: `Tests run: 11, Failures: 0`.

**♻️ REFACTOR**

Se extrajeron las constantes `MIN_AGE`/`MAX_AGE` y se documentó el
orden de evaluación de reglas con comentarios `// R1`...`// R4` en
`registerVoter`, anticipando que vendrían más reglas.

---

## Iteración 5 — Menor de edad (R5)

**🔴 RED**

```java
@Test
@DisplayName("Given edad = 17, When registro, Then UNDERAGE")
void shouldRejectUnderageAt17() { ... }

@Test
@DisplayName("Given edad = 18 (borde inferior valido), When registro, Then VALID")
void shouldAcceptAdultAt18() { ... }

@Test
@DisplayName("Given persona muerta de 15 anios, When registro, Then DEAD (R3 antes que R5)")
void shouldReturnDeadNotUnderageWhenDeadAndMinor() { ... }
```

Resultado: `Tests run: 14, Failures: 1` — solo falló la de 17 años; las
otras dos ya pasaban, confirmando que el orden R3 antes que R5 ya
estaba bien resuelto por construcción.

**🟢 GREEN**

```java
static final int LEGAL_AGE = 18;
...
if (p.getAge() < LEGAL_AGE) {
    return RegisterResult.UNDERAGE;
}
```

Resultado: `Tests run: 14, Failures: 0`.

**♻️ REFACTOR**

Código ya quedaba limpio con las constantes y comentarios de la
iteración anterior; no se necesitaron cambios adicionales.

---

## Iteración 6 — Duplicados (R6)

**🔴 RED**

```java
@Test
@DisplayName("Given un id ya registrado, When registro de nuevo, Then DUPLICATED")
void shouldRejectWhenIdIsDuplicated() {
    Person first = new Person("Carlos", 200, 30, Gender.MALE, true);
    Person second = new Person("Carla", 200, 25, Gender.FEMALE, true);

    RegisterResult firstResult = registry.registerVoter(first);
    RegisterResult secondResult = registry.registerVoter(second);

    assertEquals(RegisterResult.VALID, firstResult);
    assertEquals(RegisterResult.DUPLICATED, secondResult);
}
```

Resultado: `Tests run: 15, Failures: 1` —
`RegistryTest.shouldRejectWhenIdIsDuplicated: expected: <DUPLICATED> but was: <VALID>`.

**🟢 GREEN**

Esta regla es la única que convierte a `Registry` en un objeto con
estado:

```java
private final Set<Integer> registeredIds = new HashSet<>();
...
if (registeredIds.contains(p.getId())) {
    return RegisterResult.DUPLICATED;
}
registeredIds.add(p.getId());
return RegisterResult.VALID;
```

Resultado: `Tests run: 15, Failures: 0`.

**♻️ REFACTOR**

Se documentó explícitamente por qué `registeredIds` **debe** ser un
campo de instancia y no estático: si fuera estático, dos objetos
`Registry` distintos compartirían memoria de ids, y la propiedad
`elResultadoNoDependeDeLaInstancia` (ver [[Escenarios BDD]]) se
rompería — dos `Registry` "nuevos" ya no serían realmente
independientes entre sí.

---

## Cierre de la fase TDD

Con las 6 iteraciones completas, el archivo `Registry.java` implementa
las 7 reglas de negocio en un único método `registerVoter`, evaluadas
en orden estricto R1 → R7, con 21 pruebas respaldándolo (12 por
ejemplo + 7 propiedades jqwik + 2 sobre `Person`).