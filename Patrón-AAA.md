# Patrón AAA (Arrange–Act–Assert)

Todas las pruebas por ejemplo de `RegistryTest.java` y `PersonTest.java`
siguen el patrón AAA, marcado explícitamente con comentarios en cada
método: separa **qué se prepara**, **qué se ejecuta** y **qué se
verifica**, para que cualquier prueba se lea de arriba a abajo sin
tener que inferir en qué fase está cada línea.

## Ejemplo completo

```java
@Test
@DisplayName("Given un id ya registrado, When registro de nuevo, Then DUPLICATED")
void shouldRejectWhenIdIsDuplicated() {
    // Arrange
    Person first = new Person("Carlos", 200, 30, Gender.MALE, true);
    Person second = new Person("Carla", 200, 25, Gender.FEMALE, true);

    // Act
    RegisterResult firstResult = registry.registerVoter(first);
    RegisterResult secondResult = registry.registerVoter(second);

    // Assert
    assertEquals(RegisterResult.VALID, firstResult);
    assertEquals(RegisterResult.DUPLICATED, secondResult);
}
```

- **Arrange** — se construyen los dos objetos `Person` que la prueba
  necesita, con valores explícitos y con propósito (mismo `id=200` a
  propósito, para forzar la duplicidad).
- **Act** — se ejecuta la acción bajo prueba dos veces, guardando cada
  resultado en una variable con nombre propio (`firstResult`,
  `secondResult`), en vez de encadenar llamadas dentro del `assert`.
- **Assert** — se verifican ambos resultados por separado, dejando
  explícito qué se esperaba en cada paso del escenario.

## Pautas seguidas en todo el proyecto

1. **Un `@BeforeEach` centraliza el Arrange común.** `registry = new
   Registry();` se repite en cada prueba solo por la creación del
   objeto bajo prueba; los datos específicos del caso (`Person`) se
   arman dentro de cada test, no en el `setUp()`, para que cada prueba
   sea legible de forma aislada.
2. **El Act nunca se mezcla con el Assert.** Incluso en pruebas de una
   sola línea de resultado, se guarda el resultado en una variable
   (`RegisterResult result = registry.registerVoter(person);`) antes
   de compararlo, en vez de anidar la llamada dentro de `assertEquals`.
3. **Un solo concepto por Assert.** Las pruebas verifican un resultado
   por vez (salvo casos como `shouldRejectWhenIdIsDuplicated`, donde
   dos resultados forman parte del mismo escenario de negocio y
   separarlos en dos pruebas distintas perdería la relación causal
   entre ellos).
4. **Los `@DisplayName` documentan el Arrange y el Assert esperado en
   lenguaje natural** (`"Given ..., When ..., Then ..."`), lo que
   conecta directamente el patrón AAA con los escenarios BDD (ver
   [[Escenarios BDD]]) — son, en la práctica, la misma información en
   dos formatos distintos.

## Casos límite del patrón

En `RegistryPropertiesTest.java` las propiedades jqwik siguen el mismo
patrón, pero el Arrange lo genera la librería (los `@ForAll`) en vez
del código de la prueba:

```java
@Property
void todoMenorDeEdadEsRechazado(
        @ForAll @IntRange(min = 1, max = 100_000) int id,
        @ForAll @IntRange(min = 0, max = 17) int edad,
        @ForAll("generos") Gender genero) {

    // Arrange (con datos generados por jqwik, no fijos)
    Person menor = new Person("X", id, edad, genero, true);

    // Act + Assert (jqwik ejecuta esto cientos de veces con distintos Arrange)
    assertEquals(RegisterResult.UNDERAGE, new Registry().registerVoter(menor));
}
```

Aquí el Act y el Assert quedan en la misma línea por convención de
jqwik (el valor de retorno se compara directamente), pero la
separación conceptual de las tres fases se mantiene igual.