# Conceptos básicos utilizados en JavaScript

## **1.- Que tipos de bucles hay en JS?**

Una de las principales ventajas de la programación es la posibilidad de crear bucles y repeticiones para tareas específicas, y que no tengamos que realizar el mismo código varias veces de forma manual.

En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva  false.

![](https://www.elvisualista.com/wp-content/uploads/2016/05/g-9.1-bucle-for.png)

Los bucles nos permiten simplificar nuestro código, que sea más fácil de leer e incluso más fácil de modificar y mantener.

Los diversos mecanismos de bucle ofrecen diferentes formas de determinar los puntos de inicio y terminación del bucle. Hay varias situaciones que son fácilmente atendidas por un tipo de bucle que por otros.


![](https://lenguajejs.com/fundamentos/estructuras-de-control/flujo-de-ejecucion/bucles-flujo-repeticion.png)


JavaScript dispone de múltiples tipos de bucles que te permitirán iterar diferentes elementos. Vamos a ver cuáles son y cómo puedes utilizarlos, además de ver también uno o varios ejemplos de cada uno de ellos.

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

## Bucle for in

Un bucle for...in solo itera sobre propiedades enumerables que no son símbolo. Los objetos creados a partir de constructores integrados como Arrayy Object han heredado propiedades no enumerables de *Object.prototype* y *String.prototype*, como el método [indexOf()]El bucle iterará sobre todas las propiedades enumerables del objeto en sí y aquellas que el objeto hereda de su cadena de prototipos (las propiedades de los prototipos más cercanos tienen prioridad sobre las de los prototipos más alejados del objeto en su cadena de prototipos).

*Sintaxis*

for (variable in object) {
...
}


**variable**: Un nombre distinto es asignado a la variable en cada iteración.

**objeto**: Objeto cuyas propiedades enumerables (no de tipo symbol) son iteradas.

*Ejemplo*
~~~JS
const objeto = { color: 'azul', lados: '6' };

for (let propiedad in objeto) {

  // Muestra la nombre de la propiedad
  console.log(propiedad);

  // Muestra el valor de la propiedad
  console.log(objeto[propiedad]);
}
~~~

![](https://estilow3b.com/wp-content/uploads/2021/05/6-JavaScript-Bucles-Declaracion-for-in.png)

## Bucle for of

Este bucle es similar al bucle **forEach**, con la diferencia de que en este bucle es posible usar la sentencia break. Fue introducido en ES6 y, a diferencia del bucle **forEach**, el bucle **for of** no se incluye como una propiedad de los arrays, sino como un bucle nativo. También puedes usar el bucle **for of** con un objeto, obteniendo el valor de cada propiedad en cada iteración.

La diferencia con en bucle **for in** es que, mientras que en bucle **for in** iteras los nombres de las propiedades, en el bucle **for of** iteras los valores de las propiedades.

*Sintaxis*

~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

for (const letra of letras) {
  // Muestra la letra actual  
  console.log(letra);
}
~~~

#### Contenidos del bucle: for of

+ Sentencia break:

A diferencia del bucle forEach, podrás usar la sentencia break para romper el bucle en cualquier momento, tal y como puedes ver en este ejemplo:

~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

for (const letra of letras) {
  console.log(letra);
  if (letra === 'c') {
    break;
  }
}
~~~
De esta forma, el bucle finalizará su ejecución cuando se llege a la iteración en la que la variable letra tiene el valor 'c',  momento en el que se ejecutará la sentencia break.

+ Sentencia continue

Además de usar la sentencia break, que finalizará la ejecución del bucle, también puedes usar la sentencia continue, que simplemetne se saltará la iteración actual, pasando a al siguiente:
~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

for (const letra of letras) {
  if (letra === 'c') {
    continue;
  }
  console.log(letra);
}
~~~

De este modo, se imprimirán por la consola todas las letras del ejemplo anterior a excepción de la letra 'c'.

+ Función entries()

En caso de que necesites obtener el índice del elemento actual y no solamente su valor, puedes usar la función entries(), tal y como puedes ver en este ejemplo:

~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];

for (const [indice, letra] of letras.entries()) {
  console.log(indice);
  console.log(letra);
}
~~~

El código de este ejemplo mostrará por la consola tanto el índice de la letra actual como su valor.

Si te fijas, hemos usado const en lugar de let, ya que el bucle **for of** crea un nuevo ámbito o contexto con cada nueva iteración, de modo que podemos usar const en lugar de let sin temor a obtener algún error.

## Bucle while

Este bucle se ejecutará siempre que se cumpla la condición definida. Es importante que la condición se cumpla en algún momento, siendo algo que debería suceder en el interior del bucle. Es posible usar la sentencia break para interrumpir el bucle, y también la sentencia continúe para avanzar a la siguiente iteración.

**Condición**

Una expresión que se evalúa antes de cada paso del bucle. Si esta condición se evalúa como verdadera, se ejecuta sentencia. Cuando la condición se evalúa como false, la ejecución continúa con la sentencia posterior al bucle **while**.

**Sentencia**

Una sentencia que se ejecuta mientras la condición se evalúa como verdadera. Para ejecutar múltiples sentencias dentro de un bucle, utiliza una sentencia block ({ ... }) para agrupar esas sentencias.

![](https://i.ytimg.com/vi/mhf1MTbkeTQ/maxresdefault.jpg)

__Ejemplo__

El siguiente bucle while itera mientras n es menor que tres.

~~~JS
n = 0;
x = 0;
while (n < 3) {
  n++;
  x += n;
}
~~~
Cada interación, el bucle incrementa n y la añade a x. Por lo tanto, x y n toman los siguientes valores:

+ Después del primer pase: n = 1 y x = 1
+ Después del segundo pase: n = 2 y x = 3
+ Después del tercer pase: n = 3 y x = 6

Después de completar el tercer pase, la condición n < 3 no será verdadera más tiempo, por lo que el bucle terminará.

**Ejemplo**

~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];
let i = 0;

while (i < letras.length) {

  // Muestra la letra actual
  console.log(letras[i]);

  // Muestra el índice actual
  console.log(i);
  i = i + 1;
}
~~~

## Bucle do while

Este bucle, al igual que el bucle while, se ejecutará siempre que se cumpla la condición definida. A diferencia del bucle while, que podría no llegar a ejecutarse si no se cumple al condición especificada, en bucle do while se ejecutará al menos una vez, ya que la condición se comprueba el final del bucle.

Es posible usar la sentencia break para interrumpir el bucle y también la sentencia continue par avanzar a la siguiente iteración.

![](https://estilow3b.com/wp-content/uploads/2021/05/4-JavaScript-Bucles-Declaracion-do-while.png)


**Sintaxis**
~~~JS
 do {

   *Sentencias;*

} while (*condicion*);
~~~

**sentencia(s)**: Una sentencia es ejecutada por lo menos una vez antes de que la condición o expresión booleana sea evaluada y es re-ejecutada cada vez que la condición devuelve true.

__condición:__ Aquí la condición es una expresión booleana. Si la expresión booleana evalúa a true, las sentencias son ejecutadas de nuevo. Cuando la expresión booleana devuelve false, el bucle finaliza.


**Ejemplo**

~~~JS
const letras = ['a', 'b', 'c', 'd', 'e'];
let i = 0;
do {

  // Muestra la letra actual
  console.log(letras[i]);

  // Muestra el índice actual
  console.log(i);
  i = i + 1;
} while (i < letras.length);
~~~

#### Como iterar con bucles Do while en JS

- Los bucles Do...While aseguran que el código se ejecute por lo menos una vez, y luego de esta primera ejecución, si la condición dentro del while() es true, continúa con el bucle, de otra forma, se detiene.

~~~JS
var miArray = [];
var i = 10;

do {
  miArray.push(i);
  i++;
} while(i <= 10);
~~~

![](https://media.geeksforgeeks.org/wp-content/uploads/20191023174727/1022.png)

## **2.- Cuales son las diferencias entre const, let y var?**

**Var**, **let** y **const** son palabras clave que se utilizan en JavaScript para declarar variables. Aunque todas se utilizan para almacenar valores, cada una tiene sus propias características y diferencias. Es importante entender estas diferencias para poder utilizar la palabra clave correcta en cada situación.

En programación, la declaración de variables es fundamental. Las variables son utilizadas para almacenar valores que se pueden utilizar en el código. JavaScript es un lenguaje de programación muy popular que utiliza diferentes palabras clave para declarar variables. **Var**, **let** y **const** son las más utilizadas. Aunque todas se utilizan para declarar variables, cada una tiene sus propias características y diferencias que las hacen únicas. Es importante saber cuándo y cómo utilizar cada una de estas palabras clave para mejorar la calidad del código y evitar errores.

En JavaScript, var, let y const son palabras clave utilizadas para declarar variables, pero se diferencian en su alcance y comportamiento de asignación.

![](https://i.pinimg.com/originals/41/b2/64/41b26452997c35976db99c79e5998c16.jpg)

__var__ 

Las variables declaradas con var tienen un alcance de función o global, lo que significa que son accesibles desde cualquier lugar dentro de la función o desde cualquier lugar en el archivo si se declaran fuera de una función.

* **Ambito de var**

El ámbito, significa esencialmente dónde están disponibles estas variables para su uso. Las declaraciones var tienen un ámbito global o un ámbito de función/local.

El ámbito es global cuando una variable var se declara fuera de una función. Esto significa que cualquier variable que se declare con var fuera de una función está disponible para su uso en toda la pantalla.

var tiene un ámbito local cuando se declara dentro de una función. Esto significa que está disponible y solo se puede acceder a ella dentro de esa función.

Para entenderlo mejor, tenemos el siguiente ejemplo:
~~~JS
  var saludar = "hey, hola";
    
    function nuevaFuncion() {
        var hola = "hola";
    }
~~~

Aquí, saludar tiene un ámbito global porque existe fuera de la función mientras que hola tiene un ámbito local. Así que no podemos acceder a la variable hola fuera de la función. Así que si realizamos esto:

~~~JS
 var tester = "hey, hola";
    
    function nuevaFuncion() {
        var hola = "hola";
    }
    console.log(hola); // error: hola is not defined
~~~
Obtendremos un error que se debe a que hola no está disponible fuera de la función.


* __Las variables con var se pueden volver a declarar y modificar__

Esto significa que podemos hacer esto dentro del mismo ámbito y no obtendremos un error.

~~~JS
 var saludar = "hey, hola";
    var saludar = "dice Hola tambien";
~~~

y esto también

~~~JS
 var saludar = "hey, hola";
    saludar = "dice Hola tambien";
~~~

+ __Hosting de var__

Hoisting es un mecanismo de JavaScript en el que las variables y declaraciones de funciones se mueven a la parte superior de su ámbito antes de la ejecución del código. Esto significa que si hacemos esto:

~~~JS
 console.log (saludar);
    var saludar = "dice hola"
~~~
se interpreta así:

~~~JS
  var saludar;
    console.log(saludar); // saludar is undefined
    saludar = "dice hola"
~~~

Entonces las variables con var se elevan a la parte superior de su ámbito y se inicializan con un valor de undefined.

+ __Problemas con var__

Hay una debilidad que viene con  var. Usaré el ejemplo de abajo para explicarlo:

~~~JS
var saludar = "hey, hola";
    var tiempos = 4;

    if (tiempos > 3) {
        var saludar = "dice Hola tambien"; 
    }
    
    console.log(saludar) // "dice Hola tambien"
~~~

Por lo tanto, como tiempos > 3 devuelve true, saludar se redefine para "dice Hola tambien". Aunque esto no es un problema si quieres redefinir saludar a conciencia, se convierte en un problema cuando no te das cuenta de que la variable saludar ha sido definida antes.

Si has utilizado saludar en otras partes de tu código, puede que te sorprenda la salida que puedes obtener. Esto probablemente causará muchos errores en tu código. Por eso son necesarios let y const.

__let__

Las variables declaradas con let tienen un alcance de bloque, lo que significa que solo son accesibles dentro del bloque de código donde se declaran. También se les puede reasignar un nuevo valor.

let es ahora preferible para la declaración de variables. No es una sorpresa, ya que es una mejora de las declaraciones con var. También resuelve el problema con var que acabamos de cubrir. Consideremos por qué esto es así.

+ __let tiene un ámbito de bloque__

Un bloque es un trozo de código delimitado por {}. Un bloque vive entre llaves. Todo lo que está dentro de llaves es un bloque.

Así que una variable declarada en un bloque con let  solo está disponible para su uso dentro de ese bloque. Permíteme explicar esto con un ejemplo:
~~~JS
let saludar = "dice Hola";
   let tiempos = 4;

   if (tiempos > 3) {
        let hola = "dice Hola tambien";
        console.log(hola);// "dice Hola tambien"
    }
   console.log(hola) // hola is not defined
~~~

Vemos que el uso de hola fuera de su bloque (las llaves donde se definió) devuelve un error. Esto se debe a que las variables let tienen un alcance de bloque.

+ **let puede modificarse pero no volver a declararse**

Al igual que var,  una variable declarada con let puede ser actualizada dentro de su ámbito. A diferencia de var, una variable let no puede ser re-declarada dentro de su ámbito. Así que mientras esto funciona:

~~~JS
 let saludar = "dice Hola";
    saludar = "dice Hola tambien";
~~~
esto devolverá un error:

~~~JS
let saludar = "dice Hola";
    let saludar = "dice Hola tambien"; // error: Identifier 'saludar' has already been declared
~~~
Sin embargo, si la misma variable se define en diferentes ámbitos, no habrá ningún error:

~~~JS
  let saludar = "dice Hola";
    if (true) {
        let saludar = "dice Hola tambien";
        console.log(saludar); // "dice Hola tambien"
    }
    console.log(saludar); // "dice Hola"
~~~

¿Por qué no hay ningún error? Esto se debe a que ambas instancias son tratadas como variables diferentes, ya que tienen ámbitos diferentes.

Este hecho hace que let sea una mejor opción que var. Cuando se utiliza let, no hay que preocuparse de sí se ha utilizado un nombre para una variable antes, puesto que una variable solo existe dentro de su ámbito.

Además, como una variable no puede ser declarada más de una vez dentro de un ámbito, entonces el problema discutido anteriormente que ocurre con var no sucede.

+ __Hoisting de let__

Al igual que  var, las declaraciones let se elevan a la parte superior. A diferencia de var que se inicializa como undefined, la palabra clave let no se inicializa. Sí que si intentas usar una variable let antes de declararla, obtendrás un Reference Error.

![](https://i.pinimg.com/736x/d9/93/26/d9932695d8538e6d112bac6764a41d46.jpg)

__const__

Las variables declaradas con const también tienen un alcance de bloque, pero no se les puede reasignar un nuevo valor después de ser declaradas.

**const** funciona similar a var, pero con unas cuantas diferencias grandes.
Primero, const tiene alcance de bloque, mientras que var tiene alcance de función.

*¿Qué es un bloque?*

Un bloque se refiere a cualquier espacio que esté entre llaves de apertura y cierre. Esto puede parecer confuso al principio. Escribamos nuestro ejemplo anterior, pero esta vez usando const en vez de var al declarar nuestra variable dobleDeEdad.

~~~JS
var edad = 27
if (edad) {
 const dobleDeEdad = edad + edad
 console.log(`El doble de tu edad actual es ${dobleDeEdad}`)
}
~~~
Ahora escribe dobleDeEdad en tu consola y presiona Enter. Te debería arrojar un error, dobleDeEdad is not defined ( dobleDeEdad no está definida). Esto es porque const tiene alcance de bloque: solo existe dentro del bloque donde fue definida.

La variable dobleDeEdad está 'atrapada' dentro de las dos llaves de apertura y cierre. El código que está dentro de dichas llaves si puede acceder a dobleDeEdad, pero ningún código fuera de estas lo puede hacer.

Al usar const en vez de var, nuestro problema anterior es solucionado. Nuestra variable dobleDeEdad ya no se está 'filtrando' en nuestro ámbito global innecesariamente. En cambio, solo está disponible dentro del bloque de código donde fue creada.

+ _const no puede modificarse ni volver a declararse__

Esto significa que el valor de una variable declarada con const s el mismo dentro de su ámbito. No se puede actualizar ni volver a declarar. Así que si declaramos una variable con const, no podemos hacer esto:
~~~JS
const saludar = "dice Hola";
    saludar = "dice Hola tambien";// error: Assignment to constant variable. 
~~~

ni esto:
~~~JS
const saludar = "dice Hola";
    const saludar = "dice Hola tambien";// error: Identifier 'saludar' has already been declared
~~~

Por lo tanto, toda declaración const, debe ser inicializada en el momento de la declaración.

Este comportamiento es algo diferente cuando se trata de objetos declarados con const. Mientras que un objeto const no se puede actualizar, las propiedades de este objeto sí se pueden actualizar. Como resultado, si declaramos un objeto const como este:
~~~JS
   const saludar = {
        mensaje: "dice Hola",
        tiempos: 4
    }
~~~

mientras que no podemos hacer esto:

~~~JS
 saludar = {
        palabras: "Hola",
        numero: "cinco"
    } // error:  Assignment to constant variable.
~~~
podemos hacer esto:

~~~JS
 saludar.mensaje = "dice Hola tambien";
~~~

Esto actualizará el valor de saludar.mensaje sin devolver errores.

+ __Hosting de const__

Al igual que let, const las declaraciones const se elevan a la parte superior, pero no se inicializan.

En caso de que no hayas notado las diferencias, aquí están:

+ Las declaraciones var tienen un ámbito global o un ámbito función/local, mientras que let y const tienen un ámbito de bloque.

* Las variables var pueden ser modificadas y re-declaradas dentro de su ámbito; las variables let pueden ser modificadas, pero no re-declaradas; las variables const no pueden ser modificadas ni re-declaradas.

+ Todas ellas se elevan a la parte superior de su ámbito. Pero mientras que las variables var se inicializan con undefined, let y const no se inicializan.

- Mientras que var y let pueden ser declaradas sin ser inicializadas, const debe ser inicializada durante la declaración.

![](https://miro.medium.com/v2/resize:fit:1200/0*mYuuRwjUfUOAdHpo.jpg)

### Cuando debería usar var, let o const:

La elección de cuándo usar var, let o const en JavaScript depende del alcance que se desea dar a la variable y si se requiere reasignar el valor de la variable. Aquí hay algunas pautas generales para ayudarte a decidir:

1. Usa var si necesitas una variable que sea accesible desde cualquier parte de la función en la que se declara. Ten en cuenta que las variables declaradas con var tienen alcance de función.

2. Usa let si necesitas una variable que solo sea accesible dentro del bloque en el que se declara. Las variables declaradas con let tienen alcance de bloque.

3. Usa const si necesitas una variable cuyo valor no cambie en el futuro. Las variables declaradas con const no pueden ser reasignadas una vez que se les ha asignado un valor inicial.

Es importante tener en cuenta que, aunque let y const son más modernos y se consideran mejores prácticas para la declaración de variables en JavaScript, aún hay situaciones en las que var puede ser útil, como por ejemplo en iteraciones de bucles.

### Cuál es la mejor práctica al declarar variables en JS:

La mejor práctica al declarar variables en JavaScript es utilizar let o const en lugar de var. Las variables declaradas con let y const tienen un alcance más claro y más predecible que las variables declaradas con var. Además, las variables declaradas con const son inmutables, lo que ayuda a evitar errores al cambiar accidentalmente el valor de la variable.

Otras buenas prácticas incluyen:

+ Declarar todas las variables al principio del ámbito en el que se utilizarán.

+ Asignar un valor inicial a todas las variables.

+ Utilizar nombres de variables descriptivos y legibles para facilitar la lectura y el mantenimiento del código.

+ Evitar la reasignación de valores a las variables, en especial si se han declarado con const.

+ Limitar el alcance de las variables tanto como sea posible para evitar posibles colisiones de nombres o conflictos en el código.

### Conclusion

La diferencia entre var, let y const en JavaScript es importante para entender el alcance de las variables en un programa.

Mientras que var tiene un ámbito global o un ámbito función/local, let y const tienen un ámbito de bloque. Además, las declaraciones const no pueden ser reasignadas, mientras que las declaraciones let sí pueden serlo.

Es importante tener en cuenta que var no se recomienda utilizarla, a menos de que se tenga que ejecutar el código en un ambiente que no soporte ES6. En cambio, let y const son formas más seguras de declarar variables en JavaScript.

~~~
 La elección entre var, let y const dependerá del alcance y la necesidad de reasignar valores de las variables en un programa. Es importante entender estas diferencias para escribir un código limpio y eficiente en JavaScript.
~~~

## **3. Que es una función de flecha?**

Las Arrow functions, funciones flecha o «fat arrow» son una forma corta y compacta de escribir las funciones tradicionales de Javascript. A grandes rasgos, se trata de eliminar la palabra function y añadir el texto => antes de abrir las llaves:
~~~JS
const func = function () {
  return "Función tradicional.";
};

const func = () => {
  return "Función flecha.";
};
~~~

![](https://i.ytimg.com/vi/aIKL5tQP25Y/hqdefault.jpg)

Las Funciones Flecha o Arrow Functions son una nueva sintaxis para definir funciones anónimas en JavaScript de un modo más conciso. Al ser una sintaxis abreviada, nos ahorrará bastante tiempo, además de simplificar el ámbito de la función. Es una de las características más utilizadas de [ES6]
Actualmente, la mayor parte de los navegadores soportan ya las Funciones Flecha, por lo que podemos utilizarlas sin peligro alguno. Eso sí, no están soportadas por ninguna versión de Internet Explorer.

Para definir una Función Flecha utilizamos el símbolo «=>», cuya forma nos recuerda a la de una flecha doble. No es necesario escribir ni la palabra function ni las llaves de apertura y de cierre de función, siendo un caso parecido a las Lambdas de lenguajes como Python o C#. Las funciones flecha pueden definirse en una sola línea.

**Funciones Flecha, lo básico**

Hay otra sintaxis muy simple y concisa para crear funciones, que a menudo es mejor que las Expresiones de funciones.

Se llama “funciones de flecha”, porque se ve así:
~~~JS
let func = (arg1, arg2, ..., argN) => expression;
~~~

Esto crea una función func que acepta los parámetros arg1..argN, luego evalúa la expression del lado derecho mediante su uso y devuelve su resultado.

En otras palabras, es la versión más corta de:
~~~JS
let func = function(arg1, arg2, ..., argN) {
  return expression;
};
~~~
Veamos un ejemplo concreto:
~~~JS
let sum = (a, b) => a + b;

/* Esta función de flecha es una forma más corta de:

let sum = function(a, b) {
  return a + b;
};
*/

alert( sum(1, 2) ); // 3
~~~
Como puedes ver, (a, b) => a + b significa una función que acepta dos argumentos llamados a y b. Tras la ejecución, evalúa la expresión a + b y devuelve el resultado.
~~~

Las funciones de flecha son útiles para acciones simples, especialmente las de una sola línea. Vienen en dos variantes:

Sin llaves: (...args) => expression – el lado derecho es una expresión: la función la evalúa y devuelve el resultado. Pueden omitirse los paréntesis si solo hay un argumento, por ejemplo n => n*2.
Con llaves: (...args) => { body } – las llaves nos permiten escribir varias declaraciones dentro de la función, pero necesitamos un return explícito para devolver algo.
~~~

![](https://i.ytimg.com/vi/9qvweKt-TMA/maxresdefault.jpg)

- **Sintaxis con un parámetro**

En caso de utilizar un solo parámetro, podemos obviar los paréntesis que rodean al parámetro. Como ejemplo, una función que calcule el cuadrado de un número:

~~~JS
var cuadradoEs5 = function(x) {
    return x * x;
};

// ES6
const cuadradoEs6 = (x) => { return x * x };

console.log(cuadradoEs6(3)); // 9
~~~

- **Sintaxis sin parámetros**

En caso de no utilizar ningún parámetro, tendremos que escribir igualmente los paréntesis. Como ejemplo, una función que haga un alert:
~~~JS
var holaEs5 = function() {
    alert('Hola');
};

// ES6
const holaEs6 = () => { alert('Hola'); };

holaEs6();
~~~

- **Sintaxis de expresión literal**

Las funciones flecha también pueden devolver un objeto en su forma de expresión literal. Los objetos se definen entre llaves, algo que entraría en conflicto con la definición de las funciones flecha. Es por ello que para devolver un literal tendremos que rodear a la función de paréntesis. Es decir, que además de las llaves, tendremos que colocar un paréntesis de apertura y otro de cierre. Como ejemplo, esta función que transforma dos parámetros en un objeto:
~~~JS
var agregarIdEs5 = function(id, nombre) {
    return {
        id: id,
        nombre: nombre
    }
};

// ES6
const agregarIdEs6 = (id, nombre) => ({ id: id, nombre: nombre });

console.log(agregarIdEs6(1, "Edu")); // Object {id: 1, nombre: "Edu"}
~~~

#### __Cómo utilizar las Funciones Flecha__

Vamos a ver una serie de ejemplos en los que podrás ver claramente las ventajas de las Funciones Flechas.

+ Manipulación de Arrays

Un caso de uso muy extendido de las Funciones Flecha es la manipulación de arrays. En este ejemplo vamos a definir un array de automóviles con su nombre y su precio. Seguidamente, crearemos una función para extraer los precios de todos los automóviles tanto con ES5 como con ES6:
~~~JS
const automoviles = [
    { name:'Renault Megane', precio:16000 },
    { name:'Toyota Corolla', precio:17000 },
    { name:'Honda Civic', precio:18000 }
];

// ES5
var precios = automoviles.map(function(automovil) {
    return automoviles.precio;
});

console.log(precios); // [16000, 17000, 18000]

// ES6
const precios = automoviles.map(automovil => automovil.precio);

console.log(precios); // [16000, 17000, 18000]
~~~
Como vemos, la segunda función es más corta y concisa, siendo además más fácil de leer.

Vamos a ver otro ejemplo en el que filtramos aquellos números de un array que son divisibles entre tres.
~~~JS
const array = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20];

// ES5
var divisibleEntreCuatroES5 = array.filter(function (n){
    return n % 4 === 0;
});

// ES6
const divisibleEntreCuatroES6 = array.filter(n => n % 4 === 0);

console.log(divisibleEntreCuatroES6); // [4, 8, 12, 16, 20]
~~~

#### Consideraciones acerca de las Funciones Flecha

Las Funciones Flecha, al igual que todo, tienen sus ventajas e inconvenientes. En este apartado veremos cuáles son.

Para empezar, la sintaxis de las funciones puede resultar más confusa para cierto número de personas e incluso hacer que éste sea más difícil de leer, al ser menos natural. Al menos, esto es lo que opinan algunas personas, pero lo cierto es que hay más desarrolladores a favor de su uso que en contra.

Para que no odies las Funciones Flecha por múltiples errores que podrías pensar erradamente que son fallos, hay diversas cosas que debes tener en cuenta:

1. This: La palabra this funciona de un modo diferente en las Funciones Flecha. El valor de this no puede ser modificado dentro de la función y, aunque lo intentes, comprobarás que su valor es el mismo que aquel con el que se ha llamado a la función. Los métodos call, apply y bind, tampoco alterarán su valor.

2. Constructores: Las funciones flecha no pueden ser utilizadas como constructores del mismo modo que el resto de funciones. Si utilizas la palabra reservada new con una Función Flecha, obtendrás un error. Estas funciones no tienen una propiedad prototype u otros métodos internos. Los constructores se usan habitualmente para clear objetos de una clase, así que lo mejor es que utilices las clases que también se han incorporado en ES6.

3. Generadores: Las funciones flecha no pueden ser utilizadas como generadores, que son las funciones definidas con al sintaxis *function*.

4. Argumentos: Las Funciones Flecha no disponen de una variable interna definida como arguments como sí tienen otras funciones. La variable arguments es un array que nos permite obtener los argumentos de una función, algo útil en caso de que una función tenga un número indeterminado de argumentos. Recuerda que esta funcionalidad no está disponible en las Funciones Flecha.

#### **Cuando utilizar una función flecha**

El cuándo y el dónde utilizar las Funciones Flecha depende de ti, pero aquí van tres recomendaciones.

Utiliza las funciones clásicas -function- en el ámbito global y para las propiedades definidas como Object.prototype.

Para el resto de las funciones, salvo cuando defines un constructor, que deberás utilizar class, puedes utilizar funciones flecha siempre y cuando sus particulares características no te impidan crearla. De hecho, es de esperar que al igual que ha ocurrido con let y const, este método sea el estándar para definir una función.


## **4. Que es la deconstrucción de variables?**

Destructuring es quizás una de las más grandes características agregadas a ES6 (2015) y ampliamente utilizada hoy en día, por lo que comprender que es y poder leerlo fácilmente en el código se convierte en algo necesario en tu día a día.


La deconstrucción de objetos es una sintaxis que permite desempacar valores de arreglos o propiedades de objetos en variables distintas de manera mas concisa y legible. Esto se hace utilizando una sintaxis similar a la de creación de objetos y arreglos. 

Veamos un ejemplo básico:

~~~JS
const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán'
};

const { nombre, edad, ciudad } = persona;

console.log(nombre); // Juan
console.log(edad);   // 30
console.log(ciudad); // Mazatlán
~~~
En este ejemplo, el objeto persona tiene tres propiedades: nombre, edad y ciudad. Utilizando la sintaxis de deconstrucción, creamos tres variables ( nombre, edad y ciudad) y les asignamos los valores correspondientes al objeto persona.


### ¿Qué significa desestructuración?


Es una expresión que te permite extraer o “destructurar” datos desde estructuras de datos como arreglos, objetos, mapas y conjuntos y crear nuevas variables con ese dato en particular.

Te permite extraer propiedades de un objeto, elementos de un arreglo de una manera “sencilla” y de una sola vez.

Pensemos en una estructura de datos común y una tarea repetitiva

### Beneficios de la deconstrucción de objetos

1. Código más limpio y legible : La deconstrucción reduce la cantidad de líneas de código necesarias para extraer propiedades de un objeto.

2. Asignación simultánea : Permite asignar múltiples variables en una sola línea, haciendo el código más compacto.

3. Valores por defecto : La deconstrucción permite asignar valores por defecto a variables si la propiedad no existe en el objeto.

4. Renombrado de variables : Se pueden renombrar las variables al deconstruir, lo que es útil para evitar conflictos de nombres.

Imagina que queremos extraer datos de un arreglo. ¿cómo se haría esto?
~~~JS
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];
let saludo = introduccion[0];
let nombre = introduccion[3];

console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
~~~

Podemos ver que cuando queremos extraer datos de un arreglo, tenemos que hacer lo mismo una y otra vez.

La desestructuración de ES6 facilita la extracción de estos datos. ¿De qué forma? Primero, discutiremos sobre la desestructuración con arreglos. Luego pasaremos a la desestructuración de objetos.

### Desestructuración Básica de Arreglos

Si queremos extraer datos de un arreglo, es bastante sencillo usando la sintaxis de desestructuración.

Tomando como referencia el primer ejemplo. En lugar de pasar por ese proceso repetitivo, haríamos esto:

~~~JS
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];;
let [saludo, pronombre] = introduccion;

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
~~~

#### Declarando Variables antes de la Asignación

Las variables se pueden declarar antes de ser asignadas de esta manera:

~~~JS
let saludo, pronombre;
[saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
~~~

Observa que las variables se establecen de izquierda a derecha. Así que la primera variable obtiene el primer elemento del arreglo, la segunda variable obtiene el segundo elemento, y así sucesivamente.

#### Omitiendo elementos en un Arreglo

¿Qué pasa si queremos obtener el primer y último elemento de nuestro arreglo en lugar del primero y el segundo, y queremos asignar solo dos variables? Esto también se puede hacer. Fíjate en el siguiente ejemplo:

~~~JS
let [saludo,,,nombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
~~~

*¿Qué acaba de suceder?*

Pon atención al lado izquierdo de la asignación de variables del arreglo. Observa que en lugar de tener solo una coma, tenemos tres. El separador de coma se utiliza para omitir valores en un arreglo. Por lo que, si deseas omitir un elemento en un arreglo, usa comas.

#### *Desestructurar objetos*

Para ejemplificar cómo puedes desestructurar objetos en JavaScript, primero debemos tener un objeto en mente. Supongamos entonces que tenemos el objeto character, que tiene las propiedades name, kind y role, cada una con un valor determinado.

~~~JS
let character = {

name: ‘Aragorn’,

kind: ‘human’,

role: ‘King of humans’
}
~~~

Entonces, con la desestructuración de JavaScript podemos capturar una sola de estas propiedades en una nueva variable, fuera del objeto. Para ello, utilizamos cualquiera de las palabras clave de variables, luego encerramos la propiedad en las llaves { } y, finalmente, la igualamos al objeto del que proviene. A continuación, te mostramos exactamente cómo se escribe esto:
~~~JS
let {role} = character
~~~

Ten presente que la desestructuración sucede a la izquierda del operador aritmético de igual. Es decir, sucede dentro de las llaves de la variable. Ahora que hemos desestructurado la variable de su objeto, podemos acceder a ella de manera singular. Esto nos permite, por ejemplo, pintar el valor de esta variable únicamente. Para ello, utilizamos el comando console.log y pintamos el nombre de la nueva variable, como puedes ver en las siguientes líneas de código:

~~~JS
console.log (role)
~~~

También podemos capturar más de una propiedad de un elemento al separarlas por comas dentro de la desestructuración. A continuación, verás la forma en la que lo haríamos para las propiedades name y role:
~~~JS
let {name, role} = character;
~~~

Ahora, con estas variables desestructuradas podemos acceder a ellas para pintar un string:

~~~JS
console.log (‘${name} is ${role}’)
~~~
De este modo, podemos desestructurar las propiedades de un objeto y pasarlas a ser variables individuales.

#### Desestructurar arrays

Con la sintaxis de desestructuración en JavaScript también podemos desestructurar arrays para extraer las propiedades de cada uno de sus valores. Una de las propiedades básicas que podemos extraer en un array es el índice. Si no sabes qué es este concepto, te invitamos a leer nuestro post sobre [cómo funciona el índice de un array en JavaScript](https://keepcoding.io/blog/indice-de-un-array-en-javascript/) para profundizar en él.

Para desestructurar un array en JavaScript debemos utilizar el método array.entries, del cual puedes aprender más en nuestro post llamado [array.entries de JavaScript] Entonces, supongamos que tenemos el siguiente array:
~~~JS
const arr = [1, 2, 3]
~~~

Usando el método arr.entries podemos desestructurar este array para acceder a su índice y pintar las parejas de este método:

~~~JS
Const iteratorOfTheArr = arr.entries ( );

for (const [index, value] of iteratorOfTheArr ( )) {

console.log (index, value)
}
~~~~

El resultado de estas líneas de código sería el siguiente:
~~~JS
0 1

1 2

2 3
~~~
La desestructuración en JavaScript puede encontrarse mucho más en relación a los objetos. Esto sucede porque este lenguaje de [programación] es muy rico en las posibilidades que nos da para nombrar propiedades y valores en un objeto. De manera general, cuando tenemos que estructurar datos, utilizamos los objetos. Por ello, serán los elementos que más se beneficien de la actividad de desestructurar. Por su parte, un array funciona más para acumular elementos.

### Características

+ Asignación de valores por defecto

Es posible asignar valores por defecto a las variables si la propiedad que se intenta deconstruir no existe en el objeto. Esto se hace utilizando el operador =.

~~~JS
const persona = {
  nombre: 'Juan',
  edad: 30
};

const { nombre, edad, ciudad = 'Desconocida' } = persona;

console.log(ciudad); // Desconocida
~~~

En este ejemplo, la propiedad ciudad no existe en el objeto persona, por lo que la variable ciudad toma el valor por defecto 'Desconocida'.

+ Renombrado de variables

Es posible renombrar las variables mientras se deconstruye un objeto utilizando la sintaxis propiedad: nuevo Nombre.

~~~JS
const persona = {
  nombre: 'Juan',
  edad: 30
};

const { nombre: nombreCompleto, edad: años } = persona;

console.log(nombreCompleto); // Juan
console.log(años);           // 30
~~~

En este ejemplo, la propiedad nombre se deconstruye en la variable nombre Completo y edad en años.

+ Deconstrucción anidada

La deconstrucción también puede ser utilizada en objetos anidados, permitiendo extraer propiedades de objetos dentro de otros objetos.

~~~JS
const persona = {
  nombre: 'Juan',
  direccion: {
    ciudad: 'Mazatlán',
    pais: 'México'
  }
};

const { nombre, dirección: { ciudad, pais } } = persona;

console.log(ciudad); // Mazatlán
console.log(pais);   // México
~~~

En este ejemplo, extraemos ciudad y país del objeto dirección que está anidado dentro del objeto persona.

+ Deconstruccion con parámetros de función

La deconstrucción de objetos es especialmente útil cuando se trabaja con parámetros de funciones, permitiendo pasar objetos completos y deconstruir sus propiedades directamente en la firma de la función.

~~~JS
function mostrarInformacion({ nombre, edad, ciudad }) {
  console.log(`Nombre: ${nombre}`);
  console.log(`Edad: ${edad}`);
  console.log(`Ciudad: ${ciudad}`);
}

const persona = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Mazatlán'
};
~~~

mostrarInformacion(persona);

En este ejemplo, la función mostrar Informacion recibe un objeto y deconstruye sus propiedades directamente en los parámetros.

+ Intercambio de variables

~~~JS
let a = 1, b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1
~~~

+ Deconstruccion en la Importación de Modulos

Otro uso práctico de la deconstrucción es en la importación de módulos. Cuando importamos varios elementos de un módulo, podemos deconstruirlos directamente en la declaración de importación.


import { useState, useEffect } from 'react';


En este ejemplo, deconstruimos useState y useEffect directamente desde el módulo 'react'.

+ Deconstrucción en ciclos

La deconstrucción puede ser utilizada en ciclos para iterar sobre arreglos de objetos y extraer sus propiedades de manera concisa.
~~~JS
const personas = [
  { nombre: 'Juan', edad: 30 },
  { nombre: 'Ana', edad: 25 },
  { nombre: 'Luis', edad: 28 }
];

for (const { nombre, edad } of personas) {
  console.log(`Nombre: ${nombre}, Edad: ${edad}`);
}
~~~

En este ejemplo, iteramos sobre un arreglo de objetos personas y deconstruimos nombre y edad directamente en el ciclo for...of.


**Conclusión**

La deconstrucción de objetos en JavaScript es una característica poderosa que mejora la legibilidad y eficiencia del código. Permite extraer propiedades de objetos de manera concisa, asignar valores por defecto, renombrar variables y trabajar con objetos anidados y parámetros de funciones. Su uso adecuado puede simplificar considerablemente la manipulación de datos, especialmente en aplicaciones complejas y al trabajar con API.

En resumen, la deconstrucción es una herramienta esencial en el arsenal de cualquier desarrollador de JavaScript moderno, facilitando un código más claro, conciso y mantenible. 

## **5.¿Que hace el operador de extensión en JS?**

El operador de extensión o spread operator, representado por tres puntos (…), se utiliza en JavaScript para “descomponer” los elementos de un objeto o un array.

![](https://i.ytimg.com/vi/ksatclkx84s/maxresdefault.jpg)

Es comúnmente utilizado en lógicas que impliquen la manipulación y transformación de objetos o arrays, como clonaciones, fusiones de objetos, la conversión de un string en un array de caracteres, entre otros.

**Sintaxis**

Para llamadas de funciones:
~~~
myFunction(...iterableObj);
~~~

Para arreglos literales o cadenas de caracteres:
~~~
[...iterableObj, '4', 'five', 6];
~~~

**Ejemplos**

### Spread en llamadas de función

**Reemplaza "apply"

Es frecuente usar Function.prototype.apply en casos donde quieres usar los elementos de un arreglo como argumentos de una función.
~~~JS
function myFunction(x, y, z) {}
var args = [0, 1, 2];
myFunction.apply(null, args);
~~~

Con la sintaxis expandida (spread syntax), el código anterior puede ser escrito como:
~~~JS
function myFunction(x, y, z) {}
var args = [0, 1, 2];
myFunction(...args);
~~~

Cualquier argumento en la lista de argumentos puede usar la sintáxis expandida y esto puede ser usado varias veces.
~~~JS
function myFunction(v, w, x, y, z) {}
var args = [0, 1];
myFunction(-1, ...args, 2, ...[3]);
~~~

Aquí tienes un par de ejemplos sencillos:
~~~JS
// Ejemplo en array
let array1 = [1, 2, 3];
let array2 = […array1, 4, 5, 6]; // array2 será [1, 2, 3, 4, 5, 6]

// Ejemplo en objetos
let objeto1 = { a: 1, b: 2};
let objeto2 = {…objeto1, c: 3, d: 4}; // objeto2 será {a: 1, b: 2, c: 3, d: 4}
~~~

![](https://codingsumit.com/static/5b331016fcf3a870876bb5e94916fc80/86f4e/spread.png)

+ El operador de extensión de JavaScript ( ...) expande un iterable (como una matriz) en más elementos.

+ También podemos utilizar el operador de propagación con objetos:
~~~JS
const myVehicle = {
  brand: 'Ford',
  model: 'Mustang',
  color: 'red'
}

const updateMyVehicle = {
  type: 'car',
  year: 2021,
  color: 'yellow'
}

const myUpdatedVehicle = {...myVehicle, ...updateMyVehicle}
~~~

+ Se trata del "spread operator" u operador de propagación, que nos puede ayudar a ahorrar unas cuantas líneas de código en muchas ocasiones, así como crear un código más consistente.

+ El operador spread genera una lista de valores a partir de un array.

### Funcionamiento de un Spread operator

Para nuestro ejemplo vamos a hacer uso de la función min() de la clase Math de Javascript. Por si no lo sabes, esta función espera recibir cualquier número de parámetros numéricos y devuelve el que tenga el valor menor.

Por ejemplo, podemos invocarla así.
~~~JS
Math.min(2, 5, 7, 1, 9);
~~~
Esto nos devolverá el valor 1, que es el mínimo de los parámetros enviados.

Para hacer uso del spread operator necesitamos partir de un array y conseguiremos convertir ese array en una lista de parámetros, de la siguiente manera.
~~~JS
let miArray = [2, 5, 7, 1, 9];
let minimo =Math.min(...miArray);
~~~

Como puedes ver, el operador de propagación se idéntico al operador rest. Lo único que aquí lo estamos usando en la invocación de una función.

+ El operador spread nos permite «expandir» los elementos de un iterable. Esto significa:

1. Tomar cada elemento de un iterable y separarlo de los demás.
2. Colocar cada uno de estos elementos individualmente en un nuevo contexto, como:

+ **Pasar argumentos de una función:** Pasar cada elemento como un argumento separado.
+ **Elementos de un nuevo array:** Crear un nuevo array con los elementos expandidos.
+ **Propiedades de un nuevo objeto:** Asignar cada elemento como una propiedad de un objeto.

### Como usar el operador spread en JS

1. **Identifica el iterable:**

+ **Ejemplo:** En el código const frutas = ['manzana', 'banana'];, frutas es un iterable (un array).

2. **Coloca el operador spread:**

+ **Sintaxis:** Se representa con tres puntos suspensivos (...).

+ **Ubicación:** Se coloca justo antes del iterable que quieres expandir.

+ **Función:** Indica que quieres «desempaquetar» los elementos del iterable (el array en este caso).

+ **Ejemplo:** En const nuevasFrutas = [...frutas];, los tres puntos antes de frutas indican que queremos tomar cada elemento de frutas y colocarlo individualmente en nuevasFrutas.

3. **Asigna el resultado a una variable o utilízalo directamente:**

+ **Asignación:** El resultado de la expansión suele asignarse a una nueva variable para poder utilizarlo posteriormente.

+ **Uso directo:** También puedes utilizar el resultado directamente dentro de una expresión o llamada a una función.

+ **Ejemplo:** En const nuevasFrutas = [...frutas];, estamos asignando el resultado de la expansión a la variable nuevasFrutas.

**Ejemplo**
~~~JS
// Tenemos el siguiente array
const frutas = ['manzana', 'banana'];

// Expandimos el array con el spread y asignamos el resultado a una nueva variable
const nuevasFrutas = [...frutas, 'pera'];

// Usamos el resultado directamente en una función como argumento
function mostrarFrutas(fruta1, fruta2, fruta3) {
  console.log(fruta1, fruta2, fruta3);
}
mostrarFrutas(...nuevasFrutas); // Output: manzana banana pera
~~~

**En resumen:**

+ **El operador spread nos permite tomar los elementos individuales de un iterable y utilizarlos en diferentes contextos.**

+ **Asignación:** Es común asignar el resultado de la expansión a una nueva variable para poder manipularlo posteriormente.

+ **Uso directo:** También puedes utilizar el resultado directamente en expresiones, llamadas a funciones, etc.

### **¿Por qué es útil asignar a una variable?**

1. **Reutilización:**

Puedes utilizar el resultado de la expansión en múltiples partes de tu código.

2. __Modificaciones:__

Puedes modificar el nuevo array o objeto sin afectar al original.

3. **Claridad:**

Hace que el código sea más legible y comprensible.

### **¿EN QUE OTROS ITERABLES PODEMOS USAR EL OPERADOR SPREAD EN JAVASCRIPT?**

Si bien los arrays son los iterables más comunes donde se utiliza el operador spread, en JavaScript existen otros tipos de iterables en los que también podemos aplicarlo.

#### Aquí vemos otros iterables donde puedes usar el operador spread, con ejemplos y su respectiva asignación a una variable:

1. __Strings:__ Cada carácter de un string puede ser considerado como un elemento de un iterable. Al aplicar el operador spread a un string, obtenemos un array de caracteres.
~~~JS
const saludo = "Hola";
const letras = [...saludo]; // letras será ['H', 'o', 'l', 'a']
~~~

2. **Objetos (con ciertas restricciones):** Aunque los objetos no son iterables por defecto, puedes usar el operador spread para copiar propiedades de un objeto a otro. Sin embargo, hay que tener en cuenta que:

+ **Solo propiedades enumerables:** El operador spread copia solo las propiedades enumerables de un objeto.

+ **Orden no garantizado:** El orden en el que se copian las propiedades no está garantizado, ya que los objetos no tienen un orden definido para sus propiedades.

+ **Ejemplo:**
~~~JS
const persona = { nombre: 'Juan', edad: 30 };
const nuevaPersona = { ...persona, ciudad: 'Madrid' };
~~~

3. **Sets:** Los sets son colecciones de valores únicos. Al aplicar el operador spread a un set, obtenemos un array con los elementos del set.

4. **Maps:** Los maps son estructuras de datos que almacenan pares clave-valor. Al aplicar el operador spread a un map, obtenemos un array de arrays, donde cada subarray contiene una clave y un valor.

**Limitaciones:**

+ **Objetos:** Como mencioné, el operador spread con objetos tiene algunas limitaciones en cuanto al orden de las propiedades y las propiedades no enumerables.
+ **Iteradores personalizados:** Aunque el operador spread funciona con muchos iterables predefinidos en JavaScript, puede que no funcione con todos los iteradores personalizados.

### Para que sirve el operador spread en JS

Algunos ejemplos útiles en los cuales se usa el operador spread:

1. Copiar arrays o concatenarlos
~~~JS
const numeros = [1, 2, 3];
const copiaNumeros = [...numeros]; // Crea una copia exacta del array
console.log(copiaNumeros); // [1, 2, 3]

const masNumeros = [...numeros, 4, 5];
console.log(masNumeros); // [1, 2, 3, 4, 5]
~~~

#### **Explicación:**

+ **Copiar arrays:**

Al usar el operador spread (...numeros), estás «desempaquetando» todos los elementos del array numeros y colocándolos en un nuevo array. Esto crea una copia superficial (shallow copy), es decir, copia los valores, pero no referencia al array original. Así, puedes modificar copiaNumeros sin afectar a numeros.

+ **Concatenar:**

En el caso de mas numeros, se combina el contenido del array numeros con los valores adicionales 4 y 5. El operador spread es útil para crear nuevos arrays sin necesidad de usar métodos como concat.

#### **Casos en la práctica real donde es común copiar arrays o concatenarlos:**

+ **Copiar arrays:** Duplicar datos para pruebas o para trabajar con una versión sin alterar el original, como una lista de productos antes de aplicar un filtro o una ordenación.

+ **Concatenar:** Crear un nuevo array de datos, por ejemplo, al combinar productos de distintas categorías en un catálogo.

2. **Combinar objetos:
~~~JS
const persona = { nombre: 'Manuel', edad: 35 };
const direccion = { ciudad: 'Quilmes', pais: 'Argentina' };

const perfilCompleto = { ...persona, ...direccion };
console.log(perfilCompleto);
// { nombre: 'Manuel', edad: 35, ciudad: 'Quilmes', pais: 'Argentina' }
~~~

**Explicación:**

+ El operador spread «descompone» cada propiedad del objeto persona y las inserta en el nuevo objeto perfilCompleto. Luego, hace lo mismo con las propiedades del objeto direccion.

+ Si hay propiedades con el mismo nombre en ambos objetos, la última sobrescribe las anteriores. Por ejemplo:
~~~JS
const persona = { nombre: 'Manuel', edad: 35 };
const direccion = { nombre: 'Alejandro', ciudad: 'Quilmes' };
const perfilCompleto = { ...persona, ...direccion };
console.log(perfilCompleto); 
// { nombre: 'Alejandro', edad: 35, ciudad: 'Quilmes' }
~~~

Esto es ideal para fusionar o actualizar objetos de manera limpia y sin mutar los originales.

![](https://i.ytimg.com/vi/Q0FWR7HlgyY/hqdefault.jpg)

#### **Casos en la práctica real donde es común combinar objetos:**

+ Fusionar datos de un formulario de usuario (datos personales y dirección) antes de enviarlos a un backend para su procesamiento.

+ Actualizar un estado en React, por ejemplo, añadir información adicional a un estado existente sin sobreescribirlo completamente.

3. **Pasar argumentos a una funcion**
~~~JS
const numeros = [3, 5, 7];
console.log(Math.max(...numeros)); // 7
~~~

**Explicación:**

+ El método Math.max espera recibir varios argumentos separados por comas (por ejemplo, Math.max(3, 5, 7)).

+ Usando el operador spread, el array numeros se «expande» en los elementos individuales 3, 5 y 7, lo que permite pasar el array completo como si fueran múltiples argumentos.

+ Esto es muy útil cuando no sabes cuántos elementos tendrá el array, ya que evita escribirlos manualmente.

#### Casos en la práctica real donde es común pasar argumentos a una función:

+ Pasar un array dinámico de precios a Math.min o Math.max para obtener el precio mínimo o máximo en una tienda en línea.

+ Utilizarlo en una función personalizada para calcular promedios o estadísticas a partir de valores almacenados en arrays.

4. **Convertir strings en arrays**
~~~JS
const palabra = 'JavaScript';
const letras = [...palabra];
console.log(letras);
// ['J', 'a', 'v', 'a', 'S', 'c', 'r', 'i', 'p', 't']
~~~

**Explicación:**

+ Las cadenas de texto (string) son iterables, lo que significa que puedes usar el operador spread para descomponer cada carácter de la cadena en elementos individuales dentro de un array.

+ En este caso, ...palabra descompone 'JavaScript' en ['J', 'a', 'v', 'a', 'S', 'c', 'r', 'i', 'p', 't'].

+ Esto es útil para manipular cada carácter de un string como si fuera un elemento separado, lo cual sería más difícil con métodos tradicionales.

#### Casos en la práctica real donde es común convertir strings en arrays:

+ Descomponer una palabra ingresada por un usuario para analizarla, por ejemplo, verificar si contiene caracteres específicos en un validador de contraseñas.

+ Crear animaciones de texto donde cada carácter se convierte en un elemento HTML separado.

### Uso del operador rest en combinacion con el operador Spread

Estos dos operadores muchas veces los encontramos de la mano, usados en el mismo ejemplo.

Por ejemplo, pongamos una función que recibe cualquier número de cadenas por parámetro y nos devuelve un array con esas mismas cadenas, pero eliminados los espacios en blanco antes y después de la cadena.

![](https://miro.medium.com/v2/resize:fit:825/1*MnKILqG3DaL8d1pG1ZcNJQ.png)

Comencemos por refrescar la memoria, viendo la aplicabilidad del operador Rest en este ejemplo.
~~~JS
function limpiarEspacios(...cadenas) {
  for (let i=0; i<cadenas.length; i++) {
    cadenas[i] = cadenas[i].trim();
  }
  return cadenas;
}
~~~

En este caso hemos usado el operador "..." en la invocación de una función, luego lo que quiere decir es que una lista de parámetros la convertirá en un array.

Podemos ver el ejemplo en marcha con este código.
~~~JS
let cadenasLimpias = limpiarEspacios('hola ', ' algo ', ' más');
console.log(cadenasLimpias);
~~~

Ejecutando ese código observarás que "cadenasLimpias" es un array de cadenas, eliminadas los espacios.

Pero ¿Qué pasa si las cadenas que queremos limpiar están en un array?
~~~JS
const cadenasOriginales = ['hola ', ' algo ', ' más'];
let cadenasLimpias = limpiarEspacios(cadenasOriginales);
~~~
Esto te arrojaría un error, pues dentro de la función se intentará hacer trim() sobre un array y Javascript te diría que "cadenas[i].trim is not a function".

Bien, aquí es donde el operador spread sale al rescate, permitiendo convertir tal array en una lista de parámetros para usar en la invocación de la función.
~~~JS
const cadenasOriginales = ['hola ', ' algo ', ' más'];
let cadenasLimpias = limpiarEspacios(...cadenasOriginales);
~~~

En este caso todo irá bien, ya que el array se convertirá en una lista de parámetros, justo lo que necesita la función limpiarEspacios().

Nuevamente queremos insistir en que el operador es exactamente el mismo, es decir, usa la misma sintaxis. Solo que su función será diferente si la usas en la definición de una función o en su invocación. Al definir una función se llama "rest operator" y al invocarla se llama "spread operator".

![](https://i.redd.it/erej5eai49o91.jpg)

### **Conclusion:**

Esperamos que estas explicaciones sobre el operador spread, también llamado operador de propagación, te sirvan para incorporar nuevas alternativas y mejoras en tu código Javascript. Son muy útiles ya que nos permiten realizar de una manera muy cómoda cosas que antes de ES6 debeíamos hacer usando más líneas de código.

Aunque comparta sintaxis con el operador rest ES6, esperamos que no te lies al usarlo y puedas distinguir qué hace cada cual. Rest sirve para convertir una lista en un array y spread para hacer el paso contrario, a partir de un array generar una lista.


## **6. ¿Qué es la programación orientada a objetos?**

La Programación Orientada a Objetos (POO, o en inglés OOP) es un estilo de programación muy utilizado, donde creas y utilizas estructuras de datos de una forma muy similar a la vida real, lo que facilita considerablemente la forma de planificar y preparar el código de tus programas o aplicaciones.

![](https://edteam-media.s3.amazonaws.com/infographics/original/0ac8710b-1d6f-4f31-a5df-4a9dd3c8a903.png)

Podemos entender la programación Orientada a objetos (POO) como una forma especial de programar, más cercana a como expresaríamos las cosas en la vida real que otros tipos de programación, que permite diseñar mejor las aplicaciones, llegando a mayores cotas de complejidad, sin que el código se vuelva inmanejable.


Al programar orientado a objetos tenemos que aprender a pensar cómo resolver los problemas de una manera distinta a como se realizaba anteriormente, en la programación estructurada. Ahora tendremos que escribir nuestros programas en términos de clases, objetos, propiedades, métodos y otras cosas que veremos rápidamente para aclarar conceptos y dar una pequeña base que permita soltarnos un poco con los conceptos de este tipo de programación.

La idea básica de la POO es que usamos objetos para modelar cosas del mundo real que queremos representar en nuestros programas, y/o proporcionamos una manera simple para acceder a la funcionalidad que, de otra manera, sería difícil o imposible de usar.

Los objetos pueden contener información y código relacionados, los cuales representan información acerca de lo que estás tratando de modelar, y la funcionalidad o comportamiento que deseas que tengas. Los datos de un Objeto (y frecuentemente, también las funciones) se pueden almacenar ordenadamente (la palabra oficial es encapsular ) dentro del paquete de un objeto (al que se puede asignar un nombre específico, llamado a veces espacio de nombres ), haciendo fácil de estructurar y acceder; los objetos también se usan como almacenes de datos que se pueden enviar fácilmente a través de la red.

![](https://tecsify.com/blog/wp-content/uploads/2022/05/pooperritos.jpg)

Al programar orientado a objetos tenemos que aprender a pensar cómo resolver los problemas de una manera distinta a como se realizaba anteriormente, en la programación estructurada. Ahora tendremos que escribir nuestros programas en términos de clases, objetos, propiedades, métodos y otras cosas que veremos rápidamente para aclarar conceptos y dar una pequeña base que permita soltarnos un poco con los conceptos de este tipo de programación.

### **Problemas Comunes**

Cuando comenzamos a programar, nuestros ejemplos son bastante sencillos y faciles de controlar y modificar. Sin embargo, a medida que tenemos que programar cosas más complejas, todo se vuelve más complicado de organizar. Uno de los problemas más faciles de observar, es que comenzamos a tener una gran cantidad de variables y funciones, que al estar inconexas en nuestro código, es fácil que al seguir añadiendo más variables y funciones, nuestro código se descontrole y se vuelva muy difícil de entender.

Por esa razón, necesitamos una forma de organizar las variables y constantes, las funciones y tenerlo todo bien agrupado, de modo que con el tiempo, sea sencillo de entender, modificar y ampliar. Esa agrupación, en programación, se denomina Clase.

En la programación orientada a objetos se tiene un concepto llamado **Clase** y otro concepto llamado __Objeto__

### **Clases en Programación Orientada a Objetos**

Como habrás podido entender, las clases son declaraciones de objetos, también se podrían definir como abstracciones de objetos. Esto quiere decir que la definición de un objeto es la clase. Cuando programamos un objeto y definimos sus características y funcionalidades en realidad lo que estamos haciendo es programar una clase. En los ejemplos anteriores en realidad hablábamos de las clases coche o fracción porque sólo estuvimos definiendo, aunque por encima, sus formas.

#### Propiedades en clases

Las propiedades o atributos son las características de los objetos o ejemplares de una clase. Cuando definimos una propiedad normalmente especificamos su nombre y su tipo.

Aunque no es una manera muy correcta de hablar, nos podemos hacer a la idea de que las propiedades son algo así como variables donde almacenaremos los datos relacionados con los objetos.

#### Métodos en las clases

Son las funcionalidades asociadas a los objetos, que son implantadas o programadas dentro de las clases. Es decir, cuando estamos programando las clases, las funciones que creamos dentro asociadas a esas clases las llamamos métodos.

Aunque los métodos son como funciones, es importante que los llames métodos para que quede claro que son funciones que existen dentro del contexto de una clase, funciones que podremos invocar sobre todos los objetos creados a partir de una clase.

### **Objetos en Programación Orientada a Objetos**

Los objetos son ejemplares de una clase. A partir de una clase puedo crear ejemplares (objetos) de esa clase, que tendrán por tanto las características y funcionalidades definidas en esa clase.

Cuando creamos un ejemplar tenemos que especificar la clase a partir de la cual se creará. Esta acción de crear un objeto a partir de una clase se llama instanciar (que viene de una mala traducción de la palabra instace que en inglés significa ejemplar). Por ejemplo, un objeto de la clase fracción es por ejemplo 3/5. El concepto o definición de fracción sería la clase, pero cuando ya estamos hablando de una fracción en concreto 4/7, 8/1000, o cualquier otra, la llamamos objeto.

Para crear un objeto se tiene que escribir una instrucción especial que puede ser distinta dependiendo el lenguaje de programación que se emplee, pero será algo parecido a esto.
~~~JS
miCoche = new Coche()
~~~

Con la palabra "new" especificamos que se tiene que crear una instancia de la clase que sigue a continuación.

En este caso **"Coche"** sería el nombre de la clase. Con la palabra **"new"** se crea una nueva instancia de coche, un objeto concreto de la clase coche y ese objeto se almacena en la variable **"miCoche"**.

Dentro de los paréntesis podríamos colocar parámetros con los que inicializar el objeto de la clase coche, como podría ser su color, o su marca.

#### Estados en objetos

Cuando tenemos un objeto sus propiedades toman valores. Por ejemplo, cuando tenemos un coche la propiedad color tomará un valor en concreto, como por ejemplo rojo o gris metalizado. El valor concreto de una propiedad de un objeto se llama estado.

Para acceder a un estado de un objeto para ver su valor o cambiarlo se utiliza el operador punto.
~~~JS
miCoche.color = "rojo"
~~~

El objeto es **miCoche**, luego colocamos el operador punto y por último el nombre de la propiedad a la que deseamos acceder. En este ejemplo estamos cambiando el estado de la propiedad "color" del objeto al valor **"rojo"**. Esto lo hacemos con una simple asignación.

#### Mensajes en objetos

Un mensaje en un objeto es la acción de efectuar una llamada a un método. Por ejemplo, cuando le decimos a un objeto coche que se ponga en marcha estamos pasándole el mensaje "ponte en marcha".
Para mandar mensajes a los objetos utilizamos el operador punto, seguido del método que deseamos invocar y los paréntesis, como en las llamadas a las funciones.

~~~JS
miCoche.ponteEnMarcha()
~~~

En este ejemplo pasamos el mensaje **"ponteEnMarcha"** al objeto **"miCoche"**.

Después del nombre del método que queremos invocar hay que colocar paréntesis, igual que cuando invocamos una función. Dentro de los paréntesis irían los parámetros, si es que el método los requiere.

![](http://conogasi.org/wp-content/uploads/2017/11/conceptos-poo-progra-visual-8-638.jpg)

En JavaScript, la creación de clases y objetos se hizo posible en ES6, también conocido como ECMAScript 2015. A partir de esta versión, se pueden crear clases utilizando la sintaxis de la palabra clave class. Veamos un ejemplo simple de la definición de una clase en JavaScript:
~~~JS
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    presentarse() {
        console.log(
            `Hola, mi nombre es ${this.nombre} y tengo ${this.edad} años.`
        );
    }
}
~~~

En este ejemplo, hemos definido una clase Persona con dos propiedades: nombre y edad. También hemos agregado un método llamado presentarse que imprimirá una breve presentación de la persona.

Ahora que hemos definido nuestra clase, podemos crear objetos a partir de ella utilizando la sintaxis new.
~~~JS
const p1 = new Persona("Juan", 25);
const p2 = new Persona("María", 30);

p1.presentarse();
// Salida: Hola, mi nombre es Juan y tengo 25 años.

p2.presentarse();
// Salida: Hola, mi nombre es María y tengo 30 años.
~~~
En este ejemplo, hemos creado dos objetos a partir de la clase Persona: p1 y p2. Cada uno de ellos tiene un nombre y una edad diferente. Luego, hemos llamado al método presentarse para que cada objeto muestre una presentación diferente.

Es importante tener en cuenta que, en JavaScript, las clases son principalmente azúcar sintáctica sobre los prototipos. Esto significa que, aunque la sintaxis de clase pueda parecer más amigable para los programadores que vienen de lenguajes como Java o C++, sigue siendo importante entender cómo funciona la herencia prototípica en JavaScript.

~~~
 La definición de clases y objetos es un concepto fundamental en la programación orientada a objetos en JavaScript. Con la sintaxis class, podemos crear clases que actúen como plantillas para la creación de objetos. Es importante recordar que, aunque las clases en JavaScript pueden parecer diferentes a las clases en otros lenguajes de programación, siguen siendo una herramienta muy útil para la creación de objetos y la organización del código.
~~~

### **Métodos y Propiedades de los Objetos**

+ La Programación Orientada a Objetos (POO) es uno de los paradigmas más populares hoy en día en la programación. La mayoría de los lenguajes modernos, incluyendo JavaScript, han incorporado este paradigma, que divide la lógica de la aplicación en objetos.

+ En JavaScript, los objetos son una colección de propiedades y métodos. Las propiedades son valores asociados con el objeto, mientras que los métodos son funciones que permiten realizar acciones con el objeto. En este artículo, vamos a hablar de los métodos y propiedades de los objetos en JavaScript.

+ Uno de los métodos más populares en JavaScript es el método “hasOwnProperty”. Este método verifica si el objeto tiene una propiedad con un nombre determinado. Por ejemplo, si tenemos un objeto llamado “persona” con una propiedad llamada “nombre”, podemos verificar si esta propiedad existe usando el siguiente código:
~~~JS
var persona = { nombre: "Juan", edad: 30 };
console.log(persona.hasOwnProperty("nombre")); // true
console.log(persona.hasOwnProperty("apellido")); // false
~~~ 

Otro método interesante es __Object.keys__, que devuelve un array con los nombres de las propiedades del objeto. Por ejemplo:
~~~JS
var persona = { nombre: "Juan", edad: 30 };
console.log(Object.keys(persona)); // ["nombre", "edad"]
~~~
También podemos utilizar el método __“Object.values”__ para obtener un array con los valores de cada propiedad del objeto. Por ejemplo:
~~~JS
console.log(Object.values(persona)); // ["Juan", 30]
~~~

Además, JavaScript proporciona un método llamado “Object.assign”, que nos permite combinar objetos. Por ejemplo, podemos unir dos objetos “persona” en uno solo que tenga todas las propiedades de ambos:
~~~JS
var persona1 = { nombre: "Juan", edad: 30 };
var persona2 = { apellido: "Pérez", país: "México" };
var persona3 = Object.assign({}, persona1, persona2);
console.log(persona3); // { nombre: "Juan", edad: 30, apellido: "Pérez", país: "México" }
~~~

Por último, mencionaremos un método que nos permite eliminar una propiedad de un objeto, “delete”:
~~~JS
var persona = { nombre: "Juan", edad: 30 };
delete persona.edad; // eliminamos la propiedad "edad" del objeto "persona"
console.log(persona); // { nombre: "Juan" }
~~~

~~~
 Los métodos y propiedades de los objetos nos permiten trabajar de manera más eficiente y clara con los datos que manejamos en JavaScript. Es importante conocer estos métodos para poder exprimir al máximo el potencial de este lenguaje. ¡A seguir programando!
~~~

Ahora bien, la POO también se basa en cuatro conceptos fundamentales: abstracción, encapsulamiento, herencia y polimorfismo.

+ ***Abstracción***

Es la capacidad de un objeto de representar algo de manera similar a como se manifiesta en la vida real. En otras palabras, permite identificar las características y acciones relevantes de un objeto, ignorando aquellas que no son necesarias.

La abstracción es una técnica para ocultar detalles innecesarios y enfocarse en lo esencial. En la programación orientada a objetos, esto significa definir comportamientos abstractos para una clase sin implementarlos directamente.

En JavaScript, la abstracción se logra mediante el uso de clases abstractas y métodos abstractos. Una clase abstracta es simplemente una clase que no se puede instanciar directamente. En su lugar, se utiliza como una base para otras clases que la extienden. Un método abstracto es un método que se declara sin una implementación.

Para implementar una clase abstracta en JavaScript, debemos usar la palabra clave abstract antes del nombre de la clase. Para implementar un método abstracto, debemos declarar el método sin una implementación en la clase abstracta y luego implementarlo en cada una de sus clases hijas.
~~~JS
abstract class Animal {
  abstract hacerSonido();
}

class Perro extends Animal {
  hacerSonido() {
    console.log('Guau Guau!');
  }
}

const perro = new Perro();
perro.hacerSonido(); // "Guau Guau!"
~~~

En este ejemplo, la clase Animal es abstracta y el método hacerSonido() se declara sin una implementación. La clase Perro extiende la clase Animal y sobrescribe el método hacerSonido().
~~~
 El polimorfismo y la abstracción son conceptos muy importantes en la programación orientada a objetos. En JavaScript, podemos implementar estos conceptos utilizando clases hijas y clases abstractas. Al entender estos conceptos, podemos crear programas más flexibles y fáciles de mantener.
~~~

+ ***Encapsulamiento***

Es la técnica que permite ocultar los detalles internos de los objetos. Esto significa que el objeto interactúa con el mundo exterior a través de métodos, pero no de manera directa.

El encapsulamiento es otro concepto importante de la programación orientada a objetos. Se refiere a la capacidad de una clase de ocultar su implementación interna y exponer solo una interfaz pública para interactuar con ella. Esto nos permite mejorar la modularidad y el mantenimiento del código, ya que podemos cambiar la implementación interna de una clase sin afectar a las otras partes del programa que la utilizan.

En JavaScript, no existe una forma nativa de implementar el encapsulamiento, ya que todas las propiedades y métodos de un objeto son públicos por defecto. Sin embargo, podemos emular el encapsulamiento utilizando técnicas de clausura y funciones constructoras.
~~~JS
function Animal(nombre) {
    this.getNombre = function () {
        return nombre;
    };
    this.hablar = function () {
        console.log(`${nombre} hace ruido`);
    };
}

const miAnimal = new Animal("Tigre");
console.log(miAnimal.getNombre()); // "Tigre"
miAnimal.hablar(); // "Tigre hace ruido"
~~~
En este ejemplo, creamos una función constructora Animal que toma un nombre como parámetro. Dentro de la función constructora, definimos dos métodos: getNombre, que devuelve el nombre del animal, y hablar, que imprime un mensaje por la consola. Estos métodos tienen acceso a la variable nombre gracias a la técnica de clausura.

Luego, creamos una instancia de la función constructora Animal y llamamos a sus métodos getNombre y hablar. Como puedes ver, solo tenemos acceso al nombre del animal a través del método getNombre, y no podemos acceder directamente a la variable nombre. De esta forma, hemos emulado el encapsulamiento en JavaScript.

~~~
 La herencia y el encapsulamiento son conceptos fundamentales de la programación orientada a objetos que nos permiten reutilizar código y mejorar la modularidad de nuestras aplicaciones. En JavaScript, podemos utilizar la palabra clave extends para crear clases hijas que hereden propiedades y métodos de una clase padre, y podemos emular el encapsulamiento utilizando técnicas de clausura y funciones constructoras. Esperamos que esta guía te haya resultado útil y que puedas aplicar estos conceptos en tus propios proyectos.
~~~

+ ***Herencia***

Es la capacidad de un objeto de adquirir las características y métodos de otro. Esto permite la reutilización de código y la simplificación de su estructura.

La herencia es un mecanismo por el cual una clase puede heredar propiedades y métodos de otra clase. La clase que hereda se llama clase hija o subclase, y la clase de la que hereda se llama clase padre o superclase. De esta forma, podemos reutilizar código y evitar escribir las mismas funcionalidades en varias clases diferentes.

Para crear una clase hija en JavaScript, utilizamos la palabra clave extends seguida del nombre de la clase padre:
~~~JS
class Animal {
    constructor(nombre) {
        this.nombre = nombre;
    }
    hablar() {
        console.log(`${this.nombre} hace ruido`);
    }
}

class Perro extends Animal {
    hablar() {
        console.log(`${this.nombre} ladra`);
    }
}

const miPerro = new Perro("Fido");
miPerro.hablar(); // "Fido ladra"
~~~
En este ejemplo, creamos la clase Animal con un constructor que toma un nombre como parámetro y un método hablar que simplemente imprime un mensaje por la consola.

Luego, creamos la clase Perro utilizando la palabra clave extends para indicar que hereda de Animal. La clase Perro tiene su propio método hablar, que sobrescribe el método hablar de la clase Animal.

Finalmente, creamos una instancia de la clase Perro y llamamos su método hablar, que imprime “Fido ladra”. Como puedes ver, la clase Perro hereda la propiedad nombre y el método hablar de la clase Animal, pero también tiene su propia implementación del método hablar.

+ ***Polimorfismo***

Es la capacidad de un objeto de comportarse de distintas formas en función del contexto en el que se utiliza.

El polimorfismo es la habilidad de un objeto de tomar diferentes formas. En la programación orientada a objetos, esto significa que un objeto puede presentar diferentes comportamientos en función de su contexto. En JavaScript, el polimorfismo se logra utilizando el concepto de override.

Un método es una función que está asociada con un objeto. Cuando se llama a un método, el objeto llama a la definición del método en su propia clase. En JavaScript, puede haber múltiples definiciones del mismo método, cada una en una clase diferente. Cuando se llama a un método, el objeto llama a la definición del método en su propia clase. Si hay una definición del mismo método en una clase hija, entonces esa definición anula (override) la definición original en la clase padre.

Esto significa que un objeto de la clase hija puede tener un comportamiento diferente al comportamiento del objeto de la clase padre, incluso si están llamando al mismo método. Por ejemplo, si tenemos una clase Animal con un método hacerSonido(), y una clase hija Perro que anula el método hacerSonido(), entonces un objeto Perro hará un sonido diferente a un objeto de la clase Animal.
~~~JS
class Animal {
    hacerSonido() {
        console.log("Haciendo sonido...");
    }
}

class Perro extends Animal {
    hacerSonido() {
        console.log("Guau Guau!");
    }
}

const animal = new Animal();
animal.hacerSonido(); // "Haciendo sonido..."

const perro = new Perro();
perro.hacerSonido(); // "Guau Guau!"
~~~

![](https://cdn.goconqr.com/uploads/node/image/59229474/desktop_46a485ef-dfd0-45ed-8fe3-70aa6202e95d.jpg)

En JavaScript, estos conceptos se aplican mediante la creación de clases. Las clases son plantillas para crear objetos y establecer su estructura. Por ejemplo, podemos tener una clase Persona, que defina los datos y acciones que tendrá dicho objeto. A partir de esta clase, podemos crear varios objetos persona con los datos específicos de cada uno.

![](https://hilmer.vip/wp-content/uploads/2022/12/Programacion-OOP.jpg)

#### **Ejemplo**
~~~JS
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    caminar() {
        console.log(`${this.nombre} está caminando.`);
    }

    hablar(mensaje) {
        console.log(`${this.nombre} dice: ${mensaje}`);
    }
}

const persona1 = new Persona("Juan", 25);
const persona2 = new Persona("Ana", 30);

persona1.caminar(); // "Juan está caminando."
persona2.hablar("Hola"); // "Ana dice: Hola"
~~~

En este ejemplo, la clase Persona define los datos nombre y edad, así como las acciones caminar y hablar. A partir de esta clase, creamos dos objetos persona1 y persona2 y llamamos sus métodos para ejecutar las acciones correspondientes.

~~~
 La POO en JavaScript es una técnica que permite crear programas más organizados y escalables mediante el uso de objetos y clases. Si bien es necesario estudiar y entender los cuatro conceptos fundamentales, su aplicación puede simplificar la escritura de código y hacer el proceso de programación más eficiente.
~~~

### **Ventajas y Desventajas de la Programacion Orientada a Objetos en JS**

La programación orientada a objetos (POO) es un paradigma de programación en el que los objetos se utilizan como componentes fundamentales. En lugar de escribir el código en función de variables y funciones, el código se estructura en torno a objetos, each with its own set of data and functions. En JavaScript, POO se utiliza ampliamente, pero ¿qué ventajas y desventajas tiene este enfoque?

#### **Ventajas**

La POO tiene varias ventajas en JavaScript, algunas de las cuales son:

1. ***Reutilización***

Al utilizar objetos y clases para encapsular el código, es más fácil reutilizarlo en diferentes partes del programa. Esto significa que se puede escribir la funcionalidad una vez y reutilizarla varias veces sin tener que copiar y pegar el código.

Una de las formas más comunes en que se reutiliza el código en POO es mediante la herencia. La herencia se extiende y modifica una clase existente para crear una nueva clase que comparte la funcionalidad y características de la clase original.

2. ***Modularidad***

La POO en JavaScript ayuda a descomponer el código en módulos, que son más fáciles de entender y mantener. Cada objeto es autónomo, lo que significa que es más fácil detectar errores y solucionarlos en objetos específicos.

3. ***Encapsulamiento***

POO hace que el código sea más fácil de entender y mantener. Al encapsular el código, se limita el acceso a ciertas variables y funciones, lo que hace que el código sea más seguro y evita posibles errores. Esto también significa que puedes cambiar la implementación interna de una clase sin afectar a otras partes de tu código.

#### **Desventajas**

Aunque POO tiene muchas ventajas, también tiene algunas desventajas que deben tenerse en cuenta.

1. ***Curva de aprendizaje***

La programación orientada a objetos puede ser difícil de entender para los nuevos programadores. El concepto de objetos, clases y herencia puede ser abrumador, lo que hace que la POO sea menos accesible para los principiantes.

2. ***Velocidad***

La programación orientada a objetos puede ser más lenta que otros enfoques. Esto se debe a que la POO involucra una capa adicional de abstracción, lo que puede disminuir el rendimiento de las aplicaciones.

3. ***Tamaño del código***

POO puede llevar a un aumento en el tamaño del código, que puede dificultar su lectura y mantenimiento. Al encapsular el código en objetos y clases, el código puede parecer más largo y repetitivo.

~~~
 La programación orientada a objetos es una técnica poderosa que tiene muchas ventajas en JavaScript. Reutilización, modularidad y encapsulamiento son solo algunas de las ventajas que la POO tiene para ofrecer. Sin embargo, también tiene algunas desventajas que deben tenerse en cuenta. La curva de aprendizaje, la velocidad y el tamaño del código son algunos de los desafíos que deben superarse para aprovechar al máximo la POO en JavaScript.
~~~

### **Prácticas Recomendadas para Programar en JavaScript con Programación Orientada a Objetos**

+ La primera práctica recomendada es **nombrar adecuadamente las variables y funciones**. Es importante ser descriptivo al nombrar las variables y las funciones para que sea fácil entender el propósito que tienen en el código. Por ejemplo, si tienes una clase llamada “Coche”, es mejor llamar a la función que cambia el estado del motor de “cambiaEstadoMotor()” en lugar de “metodoA()”.

+ Otra práctica importante es **evitar el uso de variables globales**. Las variables globales pueden ser convenientes, pero pueden ser impredecibles y difíciles de depurar. Es mejor encapsular las variables dentro de una función o clase para que no interfieran con otras partes del programa.

+ También recomendamos **hacer uso de la herencia y la composición**. Estos son conceptos clave en Programación Orientada a Objetos. La herencia se usa para crear nuevas clases que heredan atributos y métodos de una clase base. La composición se usa para crear objetos complejos a partir de otros objetos más simples. Estos conceptos dan la flexibilidad de crear clases y objetos complejos a partir de componentes más simples.

+ Además, es importante **evitar la redundancia de código**. Si tienes fragmentos de código que se repiten en varias funciones o clases, trata de encapsularlos en una función independiente para evitar duplicar código en diferentes lugares del programa.

+ Finalmente, recomendamos usar comentarios en el código. Aunque es importante escribir código claro y descriptivo, también es útil para otros programadores leer comentarios que expliquen la lógica detrás del código y cómo funciona.

## **7. Que es una promesa JS?**

Una promesa (promise) es un objeto que representa la terminación o el fracaso de una operación que va a tardar un tiempo desconocido en obtener la respuesta de esa operación.

Las promesas son herramientas de los lenguajes de programación que nos sirven para gestionar situaciones futuras en el flujo de ejecución de un programa.
Una promise puede tener estos estados (PromiseState):


+ pending (pendiente): estado inicial, aún no se ha resuelto, ni tampoco ha fallado.

+ fulfilled (cumplida): lo que significa que la operación se ha resuelto con éxito.

+ rejected (rechazada): lo que significa que la operación ha fallado.

El objeto promesa funciona como un contenedor para un valor que no necesariamente conocemos cuando la promesa es creada. En una operación asíncrona, nos permite asociar distintos controladores al resultado si se cumple con éxito, o a los motivos del error si ha fallado.

Las promesas nos ayudan a gestionar acciones asíncronas como peticiones a otros sitios fuera de nuestro entorno de ejecución en los cuales desconocemos el tiempo que va a tardar en ejecutarse y devolvernos esa información que hemos solicitado.

![](https://codesyariah122.github.io/assets/images/post/promise/promise.png)

+ **then**: usado para indicar qué hacer en caso que la promesa se haya ejecutado con éxito.

+ **catch**: usado para indicar qué hacer en caso que durante la ejecución de la operación se ha producido un error.

Ambos métodos debemos usarlos pasándoles la función callback a ejecutar en cada una de esas posibilidades.
~~~JS
referenciaFirebase.set(data)
  .then(function(){
    console.log('el dato se ha escrito correctamente');
  })
  .catch(function(err) {
    console.log('hemos detectado un error', err');
  });
~~~

Fíjate que "referenciaFirebase.set(data)" nos devuelve una promesa. Sobre esa promesa encadenamos dos métodos, then() y catch(). Esos dos métodos son para gestionar el futuro estado de la escritura en Firebase y están encadenados a la promesa. Por si acaso no se entiende eso, podríamos leer este mismo código de esta manera.
~~~JS
referenciaFirebase.set(data).then(function(){
  console.log('el dato se ha escrito correctamente');
}).catch(function(err) {
  console.log('hemos detectado un error', err');
});
~~~

Igual así se ve mejor qué es lo que me refiero cuando digo que están encadenados. Insisto en esto para que nos demos cuenta que los then() y catch() forman parte de la misma cosa (la promesa devuelta por el método set() de Firebase). Además, porque encadenar promesas es algo bastante normal y así nos vamos familiarizando.

### Uso **'Then'** para encadenar promesas

Imagina que quieres hacer algo y repetirlo por cuatro veces, ejecutando la función hacerAlgoPromesa() repetidas veces, de manera secuencial, una después de la otra.
~~~JS
hacerAlgoPromesa()
.then( hacerAlgoPromesa )
.then( hacerAlgoPromesa )
.then( hacerAlgoPromesa )
~~~

Para tomar varias llamadas asíncronas y sincronizarlas una luego de la otra, podeos utilizar el encadenamiento de promesas. Esto nos permite utilizar el valor resultante de una promesa en subsecuentes callbacks.

~~~js
Promise.resolve('alguna')
  .then(function(string) { // <-- Esto sucederá luego de que se resuelva la promesa anterior (devolviendo el valor 'alguna')
    return new Promise(function(resolve, reject) {
      setTimeout(function() {
        string += ' cosa';
        resolve(string);
      }, 1);
    });
  })
  .then(function(string) { // <-- Esto sucederá luego de que la nueva promesa del .then anterior se resuelva
    console.log(string); // <-- Se muestra 'alguna cosa' en la consola
  });
~~~

Las promesas se originaron en el ámbito de la programación funcional, aunque diversos paradigmas las han incorporado, generalmente para gestionar la programación asíncrona. 

En resumen, nos permiten definir cómo se tratará un dato que sólo estará disponible en un futuro. Es decir, mediante las promesas podemos indicar qué se realizará con ese dato más adelante cuando haya sido devuelto por un proceso asíncrono.

Ahora con ES6 podemos beneficiarnos de las ventajas de las promesas a la hora de escribir un código más limpio y claro. 
~~~
Aunque en Javascript las promesas se introdujeron en ES6 (estándar ECMAScript 2015), lo cierto es que se vienen usando desde hace tiempo, ya que varias librerías las habían implementado para solucionar sus necesidades de una manera más elegante. Aunque ahora estas bibliotecas independientes para implementar promesas en Javascript están en desuso, durante un tiempo se utilizaron bastante, como único propósito facilitar la mejora del código asíncrono, antes que el propio Javascript "Vanilla" las incorporarse.
~~~

Una promesa es un objeto que representa la terminación o el fracaso de una operación asíncrona, y el valor resultante.
~~~JS
var promise = new Promise(function(resolve, reject) {
  // hacemos algo, entonces…

  if (/* todo funciono */) {
    resolve("Mira, funcionó!");
  }
  else {
    reject(Error("Se rompe"));
  }
});
~~~

### Porque usar promesas en JavaScript?

Cada vez que esperemos información que no estén directamente bajo nuestro control, deberíamos recibir una promesa. Las promesas van a evitar que la aplicación se bloquee cada vez que tengamos que esperar un resultado que vaya a tardar un tiempo desconocido, la devolución de unos datos pedidos a una API, eventos, acciones de usuario, etc.

Un caso real podrías ser la petición de datos a una API, esta, a su vez depende de un servidor o una base datos y puede tarde un tiempo desconocido en responder, así que sin una promesa, al ejecutarse la petición nuestra aplicación se quedaría esperando la respuesta hasta recibirla el tiempo que fuera (en el mejor de los casos de que la recibamos y no sea esta un error.)
 

### Ejemplos de Promesas en JavaScript: Cómo Crear tus propios Promise

Para consumirlas, usaremos .then, async/await, pero ¿cómo creamos una promesa?, hay varias maneras:

#### **new Promise**

Crearemos una instancia del objeto Promise y le pasaremos como callback (resolve, reject) donde:

+ resolve: Devuelve un nuevo objeto Promise que se resuelve con el valor dado: resolve(valor). 

+ reject: Devuelve un nuevo objeto Promise que se rechaza por el motivo indicado: reject(motivo).
~~~JS
const miPromesa = new Promise((resolve, reject) => {
          const exito = true; 
          // const existo = false;

          if (exito) {
            resolve("¡Éxito!");
          } else {
            reject("Ups.. hubo un error.");
          }
        });
      }
~~~

#### **Promise.withResolvers()**

Esto devuelve la promesa, pero además reject y resolve por separado.

*Ejemplo:*

![](https://carontestudio.com/blog/wp-content/uploads/2024/08/image-2.png)

Puede ser útil si queremos pasar los métodos resolve y reject a otras partes de tu aplicación en lugar de hacer el trabajo dentro de la propia promesa.

#### **Async**

Escribiendo delante de una función “async”, esto cambiará la función y pasará de devolver una función convencional a devolver una promesa. Lo bueno de estas es que devolveremos un valor o una promesa, no tenemos que utilizar el método resolve, simplemente “return”.
~~~JS
async function fetchData() { return "Datos recibidos"; }
console.log(fetchData())
console.log( await fetchData())
~~~

![](https://www.freecodecamp.org/espanol/news/content/images/2021/03/maxresdefault-1-.jpg)

### Promesas rechazadas en JavaScript

Una promesa también puede ser rechazada. La mayoría del tiempo, se rechazan porque JS encuentra algún tipo de error mientras ejecuta el código asincrónico. En ese escenario, llama la función reject().

Mira un ejemplo simple e inventado de como una promesa puede ser rechazada:

~~~JS
const miPromesa = new Promise((resolve, reject) => {
  let a = false;
  setTimeout(() => {
    return (a) ? resolve('se encontró a'): reject('lo siento, no se encontró a');
  }, 300);
}); 
~~~

¿Puedes encontrar la razón por la cual esta promesa es rechazada? Si dijiste “porque a no es falso” !Felicitaciones¡

La promesa en este ejemplo se resolverá con un rechazo, después de un tiempo de espera de 3 segundos, porque la declaración (a)? se resuelve en falso, lo que desencadenará reject.

### Procesamiento de múltiples Promesas en JS

#### *Promesas en secuencia*

En muchos casos unas promesas dependen de otras, es decir, tienes que esperar que una promesa haya terminado y, con su resultado, ejecutar otra. En estos casos decimos que las promesas deben ejecutarse en secuencia.

El ejemplo más típico de realización de una promesa en secuencia es el que hacemos para resolver una solicitud Ajax mediante Fetch, dado que para obtener el JSON de un servicio web necesitamos encadenar dos promesas. La primera para recibir una respuesta del servidor y la segunda para procesar esa respuesta y quedarnos con el cuerpo en un objeto.

La manera de ejecutar promesas en secuencia es encadenar varios "then", como puedes ver aquí.
~~~JS
fetch("https://jsonplaceholder.typicode.com/todos/")
  .then( response => response.json() )
  .then( json => console.log(json) )
~~~
La función fetch() devuelve una promesa, que se resuelve cuando se recibe la respuesta del servidor. El primer "then" recibe la respuesta del servidor. Puedes examinar la respuesta para ver si es válida o verificar cualquier otra cosa. Sin embargo aquí solamente ejecutamos response.json() para obtener el objeto de respuesta. El método response.json() devuelve otra promesa que se encadena. El segundo "then" se ejecuta cuando se resuelve la segunda promesa y en él recibimos ya el json procesado y podemos hacer cualquier cosa con él.

#### *Promesa en paralelo

No siempre se necesitan ejecutar todas las promesas una detrás de otra. Muchas veces no son dependientes entre sí y podemos ejecutarlas a la vez, para ahorrar tiempo.

Podríamos simplemente colocar el código de todas las promesas suelto e independiente entre sí. Algo como:
~~~JS
esperar(5000).then((res) => console.log("Uno"));
esperar(1000).then((res) => console.log("Dos"));
esperar(3000).then((res) => console.log("Tres"));
console.log("Fin!");
~~~

¿En qué orden piensas que se mostrarán los distintos mensajes a la consola?

Seguramente lo has adivinado…. será: "Fin! Dos Tres Uno".

Pero a veces tienes que esperar a que se ejecuten todas las promesas para luego hacer alguna acción con todos los valores de respuesta. Por ejemplo, dado el código anterior nos gustaría que el mensaje "Fin!" fuera el último que se mostrase.

![](https://desarrolloweb.com/media/5/Znu2V5kiiWuYaUrKRiNoo5R17rPUJWlXx0Wby1PK.jpeg)

### **Conclusión**

+ Las promesas son ideales para la programación asíncrona, porque mantienen el orden en el código y la sencillez, con lo que también tus programas serán más claros y fáciles de extender o depurar. Has podido aprender a trabajar con promesas, además de crear tus propias implementaciones de funciones que devuelven promesas. Con todo ello serás capaz de sacarles un gran partido a estas herramientas para la mejora del código.

+ Sin embargo, para manejar promesas de una manera más avanzada hemos podido aprender a gestionar varias a la vez, tanto en secuencia (útil cuando la ejecución de una promesa depende del resultado producido por la anterior) como en paralelo (de manera que se realicen todas a una y ahorremos tiempo), algo que seguramente te será de utilidad más de una vez en tus aplicaciones Javascript.

+ En resumen, entender qué es una promesa en JavaScript y cómo utilizarla es fundamental para manejar operaciones asíncronas de manera efectiva. Con las promesas, puedes asegurarte de que tu código sea más limpio y manejable.


## **8.- Que hacen async y await por nosotros?**

Tenemos dos partes cuando usamos async/await en nuestro código.

En primer lugar, tenemos la palabra clave async , que se pone delante de una declaración de función para convertirla en una función async.

***Await***

La sintaxis:
~~~JS
// funciona solamente dentro de funciones async
let value = await promise;
~~~

**await** hace que JavaScript espere hasta que la promesa responda y devuelve su resultado.

Aquí hay un ejemplo con una promesa que resuelve en 1 segundo:
~~~JS
async function f() {

  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("¡Hecho!"), 1000)
  });

  let result = await promise; // espera hasta que la promesa se resuelva (*)

  alert(result); // "¡Hecho!"
}

f();
~~~

La ejecución de la función es pausada en la línea (*) y se reanuda cuando la promesa responde, con result volviéndose su resultado. Entonces el código arriba muestra “¡Hecho!” en un segundo.

Una función asíncrona es una función que sabe que es posible que se use la palabra clave  await dentro de ella para invocar código asíncrono.

***async*** 

Se añade a las funciones para que devuelvan una promesa en lugar de un valor directamente.
~~~JS
const cargarDatos = async () => {
  const url = "https://jsonplaceholder.typicode.com/todos/1";
  const res = await fetch(url);
  const datos = await res.json();
  console.log(datos);
};
cargarDatos();
~~~

~~~JS
// output en la consola
{
  completed: false,
  id: 1,
  title: "delectus aut autem",
  userId: 1
}
~~~

Cuando hablamos de programación asincrónica, nos referimos a la capacidad de ejecutar múltiples tareas simultáneamente y sin bloquear el flujo principal del programa. Esto significa que podemos realizar operaciones intensivas, como llamadas a una API o consultas a una base de datos, sin tener que esperar a que se completen antes de continuar con la ejecución del código.

Aquí es donde entran en juego las palabras clave async y await. La palabra clave async se utiliza para definir una función asincrónica. Al marcar una función con async, le indicamos al intérprete que puede ejecutar otras tareas mientras espera el resultado de una operación asincrónica.

![](https://jscurious.com/wp-content/uploads/2020/12/async_await_javascript.jpg)

Una vez que tenemos una función asincrónica, podemos usar la palabra clave await dentro de ella para indicarle al intérprete que espere a que una operación asincrónica se complete antes de continuar con la ejecución del código. Esta característica es especialmente útil cuando trabajamos con promesas, ya que nos permite capturar su resultado de manera más sencilla y legible.

#### Como una funcion Async devuelve un promesa

Este es uno de los rasgos de las funciones asíncronas — se garantiza que sus valores de retorno se convertirán en promesas. Para manejar los datos devueltos por una función async podemos usar una palabra clave then para obtener los datos.
~~~JS
const cargarDatos = async () => {
  try{
    const url = "https://jsonplaceholder.typicode.com/todos/1";
    const res = await fetch(url);
    const datos = await res.json();
    return datos
  } catch(err) {
    console.log(err)
  }
};

const datos = cargarDatos().then(datos => console.log(datos));
~~~

![](https://res.cloudinary.com/matiasfha/image/upload/e_auto_contrast,g_south_west,l_text:montserrat_30:@matiasfha,x_20,y_10/c_scale,w_1024/l_logo,y_10,x_15,g_north_east,w_60/f_auto,q_auto/5c3a4f158548e32701414d254f2e4a4287e8c034-1280x710.jpg)


### **Usando async/await**

Las palabras clave async y await, implementadas a partir de ES2017, son una sintaxis que simplifica la programación asíncrona, facilitando el flujo de escritura y lectura de código; por lo que es posible escribir código que funcione de forma asíncrona, pero que se lea y estructure de forma síncrona. Async/await funciona con código basado en Promises, pero oculta las promesas para que la lectura sea más fluida y sencilla de entender.

Al definir una función como async, podemos usar la palabra clave await antes de cualquier expresión que retorne una promesa. De esta forma, la ejecución de la función externa (la función async) se pausará hasta que se resuelva la Promesa.

La palabra clave await recibe una Promesa y la convierte en un valor de retorno (o genera una excepción en caso de error). Cuando usamos await, JavaScript esperará hasta que finalice la Promesa. Si se completa con éxito (el término utilizado es fulfilled), el valor obtenido es retornado. Si la Promesa es rechazada (el término utilizado es rejected), se retorna el error arrojado por la excepción.

*Ejemplo*:
~~~JS
let response = await fetch(`https://api.com/api/user/${userId}`);
let userData = await response.json();
~~~

Solo puede usar await en funciones declaradas con la palabra-clave async, así que agréguela:
~~~JS
async function getUser(userId) {
 let response = await fetch(`https://api.com/api/user/${userId}`);
 let userData = await response.json();
 return userData.name; // no es necesario await en el return
}
~~~

Una función declarada como async significa que el valor de retorno de la función será, "por dentro de javascript", una Promesa. Si la promesa se resuelve normalmente, el objeto-promesa retornará el valor. Si arroja una excepción, podemos usar try/catch como estamos acostumbrados en los programas síncronos.

![](https://www.atatus.com/blog/content/images/2022/11/async-await-in-typescript--2-.png)

### Resumen

El comando async antes de una función tiene dos efectos:

1. Hace que siempre devuelva una promesa.

2. Permite que sea usado await dentro de ella.

El comando await antes de una promesa hace que JavaScript espere hasta que la promesa responda. Entonces:

1. Si es un error, la excepción es generada — lo mismo que si throw error fuera llamado en ese mismo lugar.
2. De otro modo, devuelve el resultado.
Juntos proveen un excelente marco para escribir código asincrónico que es fácil de leer y escribir.

### Conclusión

1. **Async/Await** es una característica poderosa de JavaScript que simplifica la programación asíncrona al permitirnos escribir y manejar código asíncrono de manera síncrona. Al utilizar las palabras clave ‘await’ y ‘async’, podemos pausar la ejecución del código hasta que una promesa se cumpla o se rechace, lo que mejora la legibilidad y facilita el desarrollo en entornos web.

2. El funcionamiento detallado de async y await en la programación web es un tema de gran relevancia en el ámbito de la programación y diseño web. Esta funcionalidad ofrece una manera más eficiente y clara de escribir código asíncrono en JavaScript, lo que puede mejorar significativamente el rendimiento y la capacidad de respuesta de las aplicaciones web.

3. El uso de async y await simplifica enormemente la forma en que se maneja el flujo asíncrono en JavaScript. Antes de su introducción, era común utilizar callbacks o Promesas encadenadas para manejar operaciones asíncronas, lo que generaba un código anidado y difícil de leer. En cambio, con async y await, es posible escribir código que se asemeje a una ejecución secuencial, lo que mejora la legibilidad y facilita el mantenimiento.

4. Cuando se utiliza async antes de una función, se indica que dicha función devuelve una Promesa. Una Promesa es un objeto utilizado para representar un valor que puede estar disponible ahora, en el futuro o nunca. Por su parte, await se utiliza dentro de una función async para indicar que se debe esperar a que una Promesa se resuelva antes de continuar con la ejecución del resto del código.

![](https://miro.medium.com/v2/resize:fit:1024/1*Utp2vV7QH6ZSCZh444-t8Q.png)
