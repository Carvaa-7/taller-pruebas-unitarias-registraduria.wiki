# Escenarios BDD

Cada regla de negocio se expresa como un escenario Given/When/Then.
Estos escenarios están directamente respaldados por las pruebas por
ejemplo en `RegistryTest.java` (sus `@DisplayName` siguen este mismo
formato) y generalizados por las propiedades jqwik en
`RegistryPropertiesTest.java`.

---

## R1 — Persona nula

```gherkin
Escenario: Rechazar un registro nulo
  Given no se provee ninguna persona (null)
  When se intenta registrar
  Then el resultado es INVALID
```
**Prueba:** `shouldReturnInvalidWhenPersonIsNull`

---

## R2 — Id inválido

```gherkin
Escenario: Rechazar un id no positivo
  Given una persona con id = 0 o id negativo
  When se intenta registrar
  Then el resultado es INVALID

Escenario (propiedad): Todo id no positivo es rechazado
  Given una persona con id en el rango [-100000, 0], viva o no,
        con cualquier edad y género
  When se intenta registrar
  Then el resultado es SIEMPRE INVALID
```
**Pruebas:** `shouldRejectWhenIdIsZero`, `shouldRejectWhenIdIsNegative`
**Propiedad:** `unIdNoPositivoSiempreEsInvalido`

---

## R3 — Persona no viva

```gherkin
Escenario: Rechazar a una persona fallecida
  Given una persona con alive = false
  When se intenta registrar
  Then el resultado es DEAD

Escenario (propiedad): Toda persona no viva es rechazada
  Given una persona no viva, con id válido, cualquier edad [0,120]
        y cualquier género
  When se intenta registrar
  Then el resultado es SIEMPRE DEAD
```
**Prueba:** `shouldRejectDeadPerson`
**Propiedad:** `unaPersonaNoVivaSiempreEsRechazada`

---

## R4 — Edad fuera de rango biológico

```gherkin
Escenario: Rechazar una edad negativa
  Given una persona viva con edad = -1
  When se intenta registrar
  Then el resultado es INVALID_AGE

Escenario: Rechazar una edad mayor a 120
  Given una persona viva con edad = 121
  When se intenta registrar
  Then el resultado es INVALID_AGE

Escenario: Aceptar el límite superior de edad válida
  Given una persona viva con edad = 120
  When se intenta registrar
  Then el resultado es VALID
```
**Pruebas:** `shouldRejectNegativeAge`, `shouldRejectInvalidAgeOver120`,
`shouldAcceptMaxAge120`

---

## R5 — Menor de edad

```gherkin
Escenario: Rechazar a un menor de edad
  Given una persona viva con edad = 17
  When se intenta registrar
  Then el resultado es UNDERAGE

Escenario: Aceptar el límite inferior de mayoría de edad
  Given una persona viva con edad = 18
  When se intenta registrar
  Then el resultado es VALID

Escenario (propiedad): Todo menor de edad es rechazado
  Given una persona viva, id válido, edad en el rango [0, 17]
        y cualquier género
  When se intenta registrar
  Then el resultado es SIEMPRE UNDERAGE

Escenario (propiedad): Todo adulto válido se registra
  Given una persona viva, id válido, edad en el rango [18, 120]
        y cualquier género, en un Registry nuevo
  When se intenta registrar
  Then el resultado es SIEMPRE VALID
```
**Pruebas:** `shouldRejectUnderageAt17`, `shouldAcceptAdultAt18`
**Propiedades:** `todoMenorDeEdadEsRechazado`, `todoAdultoValidoSeRegistra`

---

## R3 vs R5 — Precedencia de reglas

```gherkin
Escenario: La muerte tiene prioridad sobre la minoría de edad
  Given una persona con alive = false y edad = 15 (menor)
  When se intenta registrar
  Then el resultado es DEAD (no UNDERAGE)
```
**Prueba:** `shouldReturnDeadNotUnderageWhenDeadAndMinor`

---

## R6 — Duplicados

```gherkin
Escenario: Rechazar un id ya registrado
  Given una persona válida ya registrada con id = 200
  When se intenta registrar a otra persona con el mismo id = 200
  Then el primer registro es VALID
  And el segundo registro es DUPLICATED

Escenario (propiedad): El mismo id registrado dos veces es duplicado
  Given un id válido, con dos personas de edades y géneros
        cualesquiera en el rango adulto [18,120]
  When se registran ambas personas, en ese orden, en el mismo Registry
  Then la primera es SIEMPRE VALID
  And la segunda es SIEMPRE DUPLICATED
```
**Prueba:** `shouldRejectWhenIdIsDuplicated`
**Propiedad:** `elMismoIdRegistradoDosVecesEsDuplicado`

---

## Propiedades estructurales (no atadas a una regla específica)

```gherkin
Escenario (propiedad): El resultado nunca depende de la instancia
  Given la misma persona
  When se registra en dos objetos Registry recién creados, por separado
  Then ambos resultados son SIEMPRE iguales

Escenario (propiedad): registerVoter nunca falla ni devuelve null
  Given cualquier persona con cualquier combinación de atributos,
        incluidos valores extremos de id y edad
  When se intenta registrar
  Then el resultado NUNCA es null y NUNCA lanza una excepción
```
**Propiedades:** `elResultadoNoDependeDeLaInstancia`,
`nuncaDevuelveNullNiLanzaExcepcion`

La primera es la propiedad que detectaría el bug clásico de usar un
`Set` estático de ids en vez de uno de instancia (ver [[Historia
TDD]], iteración 6). La segunda es un "contrato débil" pero efectivo
para atrapar `NullPointerException` o desbordamientos en los bordes
del dominio de enteros.