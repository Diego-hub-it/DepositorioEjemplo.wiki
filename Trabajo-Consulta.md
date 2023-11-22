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
1) El tipo de dato que devolverá la función integración

El tipo de dato que devolverá será un Double

2) ¿Cuáles son los parámetros que recibe la función?

La función integración tomara cuatro parámetros:

* f: Una función que recibe un número real (Double) como entrada y devuelve otro número real (Double). Esta función representa la función f(x) que deseas integrar.
* a: El límite inferior del intervalo de integración.
* b: El límite superior del intervalo de integración.
* n: El número de subdivisiones a utilizar en el método de Simpson. Debe ser un número par para este método.

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/23715775-cbde-4062-9531-251651cafa5a)

2. Aproxima el valor de las siguientes integrales definidas usando la función
integración creada en el paso 1.

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/b9f53814-1a0c-41f8-b4b4-5f8994ba0ec7)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/4b1e2594-5b66-4230-adcd-893181c1be5a)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/8500b9a4-41de-4e12-830e-a582aae9a857)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/2e898bc3-e600-4b0e-b8f5-cbf6d343c448)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/2ddbd22c-bc97-4ac4-88f9-bdae99b0bf9b)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/a1df0c4f-0852-485b-aaf0-181d915338b9)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/789537ff-4c5b-4114-b99e-c029f254e51c)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/24a125a8-c5f0-4f6d-b304-4be8f9dcb3fe)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/7ed08433-7611-46ce-a63c-dae2d553082f)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/3239af07-1a57-4a35-8c1d-4f73ebcf1b6d)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/cee959fc-2005-44b0-8149-396cfe27d8dc)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/7ce1a917-19b2-4513-899c-556df273807a)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/1f261c35-eb49-4b9f-82a8-3ab96f28880e)

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/0c3d2e1c-413c-478c-af4b-e8abfd207f36)

3. Calcula el error que se presenta en cada aproximación. El error es igual al valor
absoluto de la resta entre el valor esperado y el valor obtenido, así:

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/735bd2ca-dd2c-42f6-8211-e3b4f42e82e8)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/73adffae-2989-418d-b11e-87f8aafa8c16)

Para calcular mas exactamente el resultado de la integral utilice el método del trapecio que da como resultado el error de la integral numero 1 el siguiente valor:

![image](https://github.com/Diego-hub-it/DepositorioEjemplo/assets/116037421/e7de9db6-c21a-4ea6-951c-9054af9a70aa)
