# Reflexión Final

## Qué se cubrió

Las 7 reglas de negocio (R1–R7) quedaron implementadas con TDD
completo, respaldadas por:

- 12 pruebas por ejemplo, cubriendo cada clase de equivalencia y cada
  valor límite identificado (edad 17/18, 120/121, id 0/-5).
- 7 propiedades jqwik, generalizando esas mismas reglas sobre rangos
  completos de entrada (miles de combinaciones por propiedad).
- 2 pruebas adicionales sobre `Person` para cerrar el hueco de
  cobertura que dejaban `getName()` y `getGender()`.
- 100% de cobertura de instrucciones y branches (JaCoCo).
- 100% de mutación, 24/24 mutantes eliminados (PIT).

El caso más interesante del proceso fue la iteración 6 (duplicados):
fue la única regla que obligó a cambiar el diseño de `Registry` de
una función pura a un objeto con estado (`Set<Integer> registeredIds`).
Ese cambio de diseño quedó protegido por la propiedad
`elResultadoNoDependeDeLaInstancia`, que detectaría inmediatamente si
alguien "optimizara" el `Set` a estático y rompiera el aislamiento
entre pruebas.

## Qué no se cubrió (o se dejó fuera a propósito)

- **No se probó el comportamiento de `Gender.UNIDENTIFIED`** de forma
  aislada, más allá de que las propiedades jqwik lo incluyen dentro
  del generador `generos()`. Como ninguna regla de negocio distingue
  por género, no había