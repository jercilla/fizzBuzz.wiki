Este repositorio contiene una pequeña utilidad para facilitar un taller de la kata **FizzBuzz** mediante **TDD** en javascript.

Una vez descargado, se usará el `index.html` como página donde mostrar los resultados del código que se debe escribir en `app.js`.

## Introducción

Si bien todo software es probado de una u otra manera, una de las posibles formas de clasificar las estrategias de _testing_ sería: 

1) Testing exploratorio/manual _(qué deja de ser viable en cuanto hacemos algo más complejo qué un TodoList)_.
2) Testing automatizado _(qué no evita el 1 pero lo reduce significativamente)_.
3) TDD como **método de programación** _(que además trae de serie el 2)_.

## Dinámica propuesta 

1) Usar la teécnica de _mob programming_

2) Empezar programando la `function fizzBuzz(number) {...}` a la _manera tradicional_, obviando la `function test() {...}` y usando la opción `RUN` y el testing exploratorio de cada paso. Destacar coste y propensión a errores de esta aproximación, extrapolando a un ejemplo real (ej: regresiones).

3) Mismo ejercicio a través de TDD, utilizando la `function test() {...}`. Destacar qué los test, una vez programados, son automatizables, sin intervemción humana y permiten detectar regresiones.


