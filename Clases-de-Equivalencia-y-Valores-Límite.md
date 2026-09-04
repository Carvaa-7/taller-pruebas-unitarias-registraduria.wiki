# Clases de Equivalencia y Valores Límite

Cada regla de negocio define particiones sobre el dominio de entrada.
Para cada partición se probó al menos un valor representativo, y en
los límites numéricos (edad) se probaron explícitamente los bordes.

## Partición por `id`

| Clase de equivalencia | Valor representativo | Resultado esperado | Prueba |
|---|---|---|---|
| Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| id = 0 (límite inferior inválido) | `0` | `INVALID` | `shouldRejectWhenIdIsZero` |
| id negativo | `-5` | `INVALID` | `shouldRejectWhenIdIsNegative` |
| id positivo válido | `1`, `10`, `200`... | evaluado por reglas siguientes | (todas las demás) |

`id = 0` es el valor límite exacto entre "inválido" y "válido"
(la frontera real está entre 0 y 1); se probó explícitamente porque
es el punto donde un error de `<` vs `<=` se manifestaría.

## Partición por `alive`

| Clase de equivalencia | Valor | Resultado esperado | Prueba |
|---|---|---|---|
| No viva | `false` | `DEAD` | `shouldRejectDeadPerson` |
| Viva | `true` | evaluado por reglas siguientes | (todas las demás) |

## Partición por `age` (con id válido y persona viva)

| Clase de equivalencia | Valor(es) probados | Resultado esperado | Prueba |
|---|---|---|---|
| Edad negativa (inválida) | `-1` | `INVALID_AGE` | `shouldRejectNegativeAge` |
| Edad > 120 (inválida) | `121` | `INVALID_AGE` | `shouldRejectInvalidAgeOver120` |
| **Límite superior válido** | `120` | `VALID` | `shouldAcceptMaxAge120` |
| Menor de edad | `0`–`17` | `UNDERAGE` | `shouldRejectUnderageAt17` (repr. `17`) |
| **Límite inferior de mayoría de edad** | `18` | `VALID` | `shouldAcceptAdultAt18` |
| Adulto | `19`–`120` | `VALID` | `shouldRegisterValidPerson` (repr. `30`) |

Los valores límite `120`, `17` y `18` son los tres puntos críticos de
esta partición: están exactamente donde el código cambia de rama
(`<=`, `<`), que es donde un error de un-off-by-one sería invisible
con valores "cómodos" como 50 o 5.

## Partición por duplicidad de `id`

| Clase de equivalencia | Escenario | Resultado esperado | Prueba |
|---|---|---|---|
| Id nunca antes registrado | primer registro de un id | `VALID` | `shouldRejectWhenIdIsDuplicated` (primera llamada) |
| Id ya registrado antes | mismo id, segunda llamada | `DUPLICATED` | `shouldRejectWhenIdIsDuplicated` (segunda llamada) |

## Caso combinado: precedencia entre reglas

| Escenario | Reglas en juego | Resultado esperado | Prueba |
|---|---|---|---|
| Persona muerta **y** menor de edad | R3 vs R5 | `DEAD` (gana R3) | `shouldReturnDeadNotUnderageWhenDeadAndMinor` |

Este caso no es una partición nueva sobre una sola variable, sino
sobre el **orden de evaluación** de las reglas: confirma que R3 se
evalúa antes que R5 en el código, tal como lo especifica el README.

## Cobertura de estas particiones con jqwik

Las tablas anteriores fijan un representante por clase a mano. Las
propiedades jqwik (ver [[Escenarios BDD]]) generalizan esto: en vez de
probar `edad = 17`, la propiedad `todoMenorDeEdadEsRechazado` prueba
los 18 valores del rango `[0, 17]` con distintas combinaciones de
`id` y `género`, y jqwik ejecuta 1000 combinaciones aleatorias por
propiedad.