## Objetivos:
* Aplicar los conocimientos sobre funciones de orden superior.
* Enviar una función como parámetro.
## Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente:

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/1134750c-b862-4123-bf48-c3b8995d552c)

En donde:

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/69b178bf-e2f0-4b95-84c8-035d44114b38)
corresponde a: 
![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/a327abca-841f-429e-94e6-7a752cecd53f)

Un ejemplo de aproximación es el siguiente:

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/d6325445-ab76-4c67-b0ec-2cece9606374)

Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integración) que use el método de Simpson para
calcular el valor aproximado de cualquier función f(x). Se recomienda analizar lo
siguiente:
1. El tipo de dato que devolverá la función integración

El tipo de dato que devolverá será un Double

2. ¿Cuáles son los parámetros que recibe la función?

La función integracion tomara cuatro parámetros:

* f: Una función que recibe un número real (Double) como entrada y devuelve otro número real (Double). Esta función representa la función f(x) que deseas integrar.
* a: El límite inferior del intervalo de integración.
* b: El límite superior del intervalo de integración.
* n: El número de subdivisiones a utilizar en el método de Simpson. Debe ser un número par para este método.

