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

Este bucle se ejecutará siempre que se cumpla la condición definida. Es importante que la condición se cumpla en algún momento, siendo algo que debería suceder en el interior del bucle. Es posible usar la sentencia break para interrumpir el bucle, y también la sentencia continue para avanzar a la siguiente iteración.

*Sintaxis*

while (condicion)

  sentencia

**Condicion**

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

#### Asignación de valores por defecto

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

#### Renombrado de variables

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

#### Deconstrucción anidada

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

#### Deconstruccion con parámetros de función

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

#### Intercambio de variables

~~~JS
let a = 1, b = 2;
[a, b] = [b, a];

console.log(a); // 2
console.log(b); // 1
~~~

#### Deconstruccion en la Importación de Modulos

Otro uso práctico de la deconstrucción es en la importación de módulos. Cuando importamos varios elementos de un módulo, podemos deconstruirlos directamente en la declaración de importación.


import { useState, useEffect } from 'react';


En este ejemplo, deconstruimos useState y useEffect directamente desde el módulo 'react'.

#### Deconstrucción en ciclos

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

+ Puedes utilizar el resultado de la expansión en múltiples partes de tu código.

2. __Modificaciones:__

+ Puedes modificar el nuevo array o objeto sin afectar al original.

3. **Claridad:**

+ Hace que el código sea más legible y comprensible.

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

4. **Convertir strings en arrays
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




