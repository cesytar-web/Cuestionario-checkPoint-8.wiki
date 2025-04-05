# Conceptos básicos utilizados en JavaScript

## 1.- Que tipos de bucles hay en JS?

Una de las principales ventajas de la programación es la posibilidad de crear bucles y repeticiones para tareas específicas, y que no tengamos que realizar el mismo código varias veces de forma manual.

En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva  false.

![](https://www.elvisualista.com/wp-content/uploads/2016/05/g-9.1-bucle-for.png)

Los bucles nos permiten simplificar nuestro código, que sea más fácil de leer e incluso más fácil de modificar y mantener.

Los diversos mecanismos de bucle ofrecen diferentes formas de determinar los puntos de inicio y terminación del bucle. Hay varias situaciones que son fácilmente atendidas por un tipo de bucle que por otros.


![](https://lenguajejs.com/fundamentos/estructuras-de-control/flujo-de-ejecucion/bucles-flujo-repeticion.png)


JavaScript dispone de múltiples tipos de bucles que te permitirán iterar diferentes elementos. Vamos a ver cuáles son y cómo puedes utilizarlos, además de ver también uno o varios ejemplos de cada uno de ellos.

![](https://media.geeksforgeeks.org/wp-content/uploads/20191023174727/1022.png)

## Bucle for

El bucle FOR es una estructura de control que permite repetir un bloque de código un número específico de veces. Es una de las estructuras de control más utilizadas y frecuentes.

El bucle for permite recorrer varios elementos de un array estableciendo un valor inicial, una condición y una acción. Puedes interrumpir el bucle utilizando la sentencia break. Además, también puedes saltar a la siguiente iteración del bucle mediante la sentencia continue.

### Como se ejecuta un bucle *for*:

1. Se ejecuta la expresión de iniciación expresiónInicial, si existe. Esta expresión normalmente inicia uno o más contadores de bucle, pero la sintaxis permite una expresión de cualquier grado de complejidad. Esta expresión también puede declarar variables.

2. Se evalúa la expresión expresiónCondicional. Si el valor de expresiónCondicionales verdadero, se ejecutan las instrucciones del bucle. Si el valor de condiciónes falso, el bucle fortermina. (Si la expresión condiciónse omite por completo, se supone que la condición es verdadera).

3. Se ejecuta la instrucción. Para ejecutar varias instrucciones, utilice una declaración de bloque ({ ... }) para agrupar esas declaraciones.

4. Si está presente, se ejecuta la expresión de actualización expresiónDeActualización.

5. El control regresa al paso 2.

#### Sintaxis

~~~JS
for (let i = 0; i < 100; i++)
{
    // hacer algo
}
~~~
Al contar desde 0, debemos parar en 99. Es decir, cuando i < 100. Es habitual al principio meter la pata con esto.

~~~JS
for ([initializacion]); [condicion]; [expresion-final]) {
   // sentencias
}
~~~
### Descripción

* __inicialización__ - Sucede antes de la primera ejecución del bucle. Esta expresión es comúnmente utilizada para crear contadores. Las variables creadas tienen un alcance (scope) limitado al cuerpo del bucle. Una vez que el bucle ha terminado su ejecución las variables son destruidas.

* __condición__ : Expresión que es evaluada antes de la ejecución de cada iteración. Si se omite, esta expresión es evaluada como verdadera. Si devuelve true, la sentencia del cuerpo del bucle se ejecuta. Si devuelve false, el bucle se detiene.

- **expresión-final**: Expresión que se ejecuta luego de cada iteración. Usualmente es utilizada para incrementar un contador. Pero también puede ser utilizada para decrementar el contador.

- **sentencia o declaración**: Código que será ejecutado repetidamente por el bucle.

Uno de los mayores problemas de los bucles FOR es el uso incorrecto que frecuentemente se ha hecho de él. Tener tres sentencias, que además son opcionales, da mucha libertad. Pero también deja hacer prácticas “muy originales” pero poco limpias.

En general, la estructura habitual, es la única que deberíais usar. Si necesitáis hacer alguna operación en el índice, hacerla dentro del bucle:
~~~JS
for (var i = 0; i < N; i++)
{    
	var indice = getIndice(i);
}
~~~

Cualquiera de estas tres expresiones o la sentencia del cuerpo del bucle pueden ser omitidas. Los bucles **For** son comúnmente utilizados para contar un cierto número de iteraciones para repetir una sentencia. Puedes utilizar una sentencia **break** para salir del bucle antes que la expresión de condición devuelva **false**.

En el siguiente ejemplo recorremos un array que contiene varias letras y mostramos en la consola tanto la letra como el índice de la iteración actual.

**Ejemplo**
~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

for (let i = 0; i < letras.length; i++) {
  
  // Muestra la letra actual
  console.log(letras[i]);

  // Muestra el índice actual
  console.log(i);
}
~~~

## Bucle forEach

El bucle **forEach** permite iterar un array. A diferencia del bucle **for**, aquí el valor del índice siempre serán el de las claves del array, y no podrás usar la sentencia break. Este bucle se define como una función que forma parte de los arrays nativos en JavaScript desde ES5, por lo que para usar este bucle debes usar la función array.forEach.


*Aquí tienes un ejemplo:*
~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

letras.forEach((letra, i) => {

  // Muestra la letra actual
  console.log(letra);

  // Muestra el índice actual
  console.log(i);
})
~~~

![](https://miro.medium.com/v2/resize:fit:1182/1*obDgPImEWv7CWzz-VnsuTQ.jpeg)

El bucle *FOREACH* es una estructura de control diseñada específicamente para recorrer y acceder a los elementos de una colección de manera simplificada.

Las colecciones de elementos son una herramienta muy útil que usaremos todos los días. Por ejemplo, podemos guardar un conjunto de números, de textos, los artículos que ha comprado un cliente, o incluso las funciones a ejecutar sobre una variable.