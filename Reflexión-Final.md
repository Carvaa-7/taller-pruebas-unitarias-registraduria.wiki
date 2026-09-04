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
  por género, no había un escenario de negocio que lo requiriera.
- **No se agregó persistencia real** (base de datos, archivo). El
  alcance del taller es la lógica de dominio pura; `registeredIds` es
  en memoria y se pierde al destruir el objeto `Registry`, lo cual es
  correcto para el problema tal como está planteado.
- **No se validó el formato del nombre** (`name`) — cadenas vacías,
  solo espacios, caracteres especiales. El README no define ninguna
  regla de negocio sobre el nombre, así que se dejó sin restricciones
  deliberadamente en vez de inventar una regla no pedida.

## Qué se mejoraría del diseño de `Registry`

- **El orden de las reglas es implícito en el orden del código.** Hoy
  `registerVoter()` es una cadena de 6 `if` consecutivos; el orden
  R1→R7 solo está documentado en comentarios (`// R1`, `// R2`...).
  Si el taller creciera con más reglas, valdría la pena extraer cada
  regla a un objeto `Rule` con un método `aplica(Person)` y evaluarlas
  en una lista ordenada explícita — así el orden sería un dato, no un
  efecto colateral de la escritura del código.
- **`MIN_AGE`, `MAX_AGE` y `LEGAL_AGE` son `static final int` dentro
  de `Registry`.** Funcionan bien para el alcance actual, pero si el
  taller pidiera parametrizar la edad legal por país o cambiarla en
  tiempo de ejecución, tendrían que convertirse en configuración
  inyectada en el constructor.
- **`registeredIds` no tiene límite de tamaño ni forma de "olvidar"
  un id** (por ejemplo, si un ciudadano fallece después de haberse
  registrado). No era un requisito del taller, pero en un sistema
  real valdría la pena decidir explícitamente esa política.

## Lección principal del proceso TDD

El ciclo RED→GREEN→REFACTOR obligó, en cada iteración, a escribir
primero el caso que *debería* fallar antes de tocar `Registry`. Esto
evitó dos errores típicos: escribir pruebas que ya pasaban sin darse
cuenta (falsos positivos, detectados porque el "rojo" nunca aparecía),
y escribir implementación de más (el ciclo obliga a escribir solo lo
mínimo para pasar el test actual, lo que mantuvo `Registry` simple
hasta el final).

PIT fue el complemento clave: JaCoCo confirmó que el código se
*ejecutaba*, pero PIT confirmó que las pruebas realmente
*verificaban* algo — la diferencia entre cobertura y calidad de
prueba quedó demostrada en la práctica con los 2 mutantes
sobrevivientes de `Person`, que JaCoCo no habría señalado como
problema (esas líneas sí se ejecutaban, solo que nada comprobaba su
resultado).