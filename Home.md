# Taller de Pruebas Unitarias — Registraduría

Simulación de las reglas de negocio para el registro de votantes,
desarrollada con TDD (Test-Driven Development) en Java, usando JUnit 5
para pruebas por ejemplo, jqwik para pruebas basadas en propiedades,
JaCoCo para cobertura y PIT para pruebas de mutación.

## Contenido de esta Wiki

- [[Historia TDD]] — los 4 ciclos Rojo-Verde-Refactor documentados
- [[Clases de Equivalencia y Valores Límite]]
- [[Escenarios BDD]]
- [[Resultados JaCoCo y PIT]]
- [[Patrón AAA]] — ejemplo comentado y pautas seguidas
- [[Reflexión Final]]

## Reglas de negocio implementadas

| Regla | Condición | Resultado |
|-------|-----------|-----------|
| R1 | Persona nula | INVALID |
| R2 | id ≤ 0 | INVALID |
| R3 | Persona no viva | DEAD |
| R4 | edad < 0 o edad > 120 | INVALID_AGE |
| R5 | edad < 18 | UNDERAGE |
| R6 | id ya registrado antes | DUPLICATED |
| R7 | Cumple todas las anteriores | VALID |

Las reglas se evalúan en este orden exacto: la primera que falla
determina el resultado. Por eso una persona muerta de 15 años da `DEAD`
y no `UNDERAGE` (R3 se evalúa antes que R5).

## Resultados finales

- 21 pruebas: 12 por ejemplo + 7 propiedades jqwik + 2 sobre `Person`
- Cobertura JaCoCo: **100%** de líneas y ramas
- Mutación PIT: **100%** (24/24 mutantes eliminados)