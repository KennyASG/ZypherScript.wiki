<style>

    .coment {
        color: gray;  /* Color comentarios */      
    }
    .reserved {
        color: green; /* Color palabras reservadas */
    }

    .puntuacion{
        color: red; /* Color signos de puntuacion */
    }

    .llave{
        color: red; /* Color llaves */
    }
</style>


# Documentación Zypherscript

Este manual de referencia describe la sintaxis y la "semántica central" del lenguaje. Es conciso, pero intenta ser exacto y completo. Proporciona una descripción detallada de la sintaxis y semántica del lenguaje de programación Zypherscript que además cubre los aspectos fundamentales del lenguaje. 

## Introducción

Bienvenido a la documentación de Zypherscript, un lenguaje de programación diseñado para ofrecer una sintaxis familiar y poderosa, con el objetivo de facilitar el desarrollo de aplicaciones de manera eficiente y expresiva. 

Esta documentación está diseñada para servir como una guía completa para el aprendizaje y el uso de Zypherscript. Desde una introducción a los conceptos básicos hasta una referencia detallada del lenguaje y la biblioteca estándar, aquí encontrarás todo lo que necesitas para comenzar a desarrollar en Zypherscript. 

¡Esperamos que disfrutes explorando Zypherscript y que encuentres esta documentación útil en tu viaje de programación! 

### ¿Qué es Zypherscript? 

Zypherscript es un lenguaje de programación creado con el propósito de combinar la familiaridad de la sintaxis de Python con la flexibilidad y la potencia para abordar una variedad de problemas de programación. Inspirado en el diseño de Python, Zypherscript busca proporcionar a los desarrolladores una experiencia intuitiva y productiva, al tiempo que promueve la legibilidad y la simplicidad del código. 

# Lenguaje

describir como es de que va a funcionar

## Alfabeto
En Zypherscript, el alfabeto principal que se utiliza es el alfabeto latino básico, que consiste en las letras de la A a la Z (mayúsculas) y de la a a la z (minúsculas). Esto se debe a que Zypherscript usa nombres de variables, identificadores y palabras clave que se componen de estas letras. 


## Declaración de variables
Se utilizan para almacenar valores que pueden ser referenciados y manipulados. Las variables en Zypherscript son dinámicas, lo que significa que no es necesario declarar su tipo de antemano, y su tipo puede cambiar durante la ejecución del programa. 
#### Sintaxis
La sintaxis para declarar una variable en Zypherscript es la siguiente:

```
nombre_de_variable = valor 
```

#### Donde
<code>nombre_de_variable</code> Es el nombre que se le asigna a la variable

<code>valor</code> Es el valor que se le asigna a la variable


#### Ejemplo

<code>
x = 5 
</br>nombre = "Juan" <br>
lista = /1, 2, 3 \ 

<span class="coment">$$ En este ejemplo, se declaran tres variables: "x" que almacena un entero, "nombre" que almacena una cadena de texto, y "lista" que almacena una lista de números. </span><br>
</code>

#### Uso
Las variables se utilizan para almacenar valores que pueden ser referenciados y manipulados en Zypherscript. Son fundamentales para almacenar datos temporales, resultados de cálculos y cualquier otra información necesaria para la ejecución del programa. 


## Palabras Clave
### Sentencia Ritarnzy 
Se utiliza dentro de una función para devolver un valor específico al punto de llamada del programa. 

#### Sintaxis
<code>
<span class="reserved"> difzy </span> nombre_funcion(parametros):
</br><span class="coment">$$ Código de la función</span><br>  
<span class="reserved"> Ritarnzy </span> valor_a_devolver 
</code>

#### Donde
```
nombre_funcion: Es el nombre de la función. 

parametros: Son los parámetros que puede tomar la función (opcional). 

valor_a_devolver: Es el valor que la función devolverá al lugar donde fue llamada. 

```
#### Ejemplo
<code>
<span class="reserved"> difzy </span> suma¡a, b!:
</br> resultado = a + b <br>  
<span class="reserved"> Ritarnzy </span> resultado
</code>

#### Uso

Puede devolver cualquier tipo de dato válido en zypherscript, incluyendo números, cadenas, listas, tuplas, diccionarios, entre otros. 


### Sentencia Felsizy 
Representa el valor booleano falso. Es una de las constantes booleanas predefinidas  y se utiliza para representar la negación o la ausencia de una condición verdadera. 
#### Sintaxis

<code>
variable = <span class="reserved"> felsizy </span>
</code>

#### Donde
<code>
variable = <span class="reserved"> felsizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera falso

#### Ejemplo
<code>
x = <span class="reserved"> felsizy </span>
</br> <span class="reserved">ofzy </span>  x: <br>
<span class="reserved">  Prontzy </span> ¡"Esto no se imprimirá"! 
</code>

#### Uso
Se utiliza en expresiones booleanas para representar una condición falsa. Puede ser utilizado en declaraciones condicionales y cualquier contexto donde se requiera una evaluación booleana

### Sentencia Nunizy
Representa la ausencia de un valor definido. Es una constante especial y se utiliza cuando no hay un valor válido para asignar a una variable o cuando se desea indicar explícitamente la ausencia de un valor. 

#### Sintaxis

<code>
variable = <span class="reserved"> Nunizy </span>
</code>

#### Donde

<code>
variable = <span class="reserved"> Nunizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera vacia

#### Ejemplo

<code>
x = <span class="reserved"> nunizy </span>
</br> <span class="reserved">ofzy </span>x: <br>
<span class="reserved">  Prontzy </span> ¡"La variable x aún no tiene un valor asignado"!
</code>

#### Uso
se utiliza para representar la ausencia de un valor válido. Puede ser utilizado como un valor de retorno de funciones que no devuelven ningún resultado, para inicializar variables que aún no tienen un valor asignado o para indicar explícitamente que una variable no tiene un valor definido. 

### Sentencia Traizy
Representa el valor booleano verdadero. Es una de las constantes booleanas predefinidas  y se utiliza para representar una condición verdadera. 

#### Sintaxis

<code>
variable = <span class="reserved"> Traizy </span>
</code>

#### Donde

<code>
variable = <span class="reserved"> Traizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera verdadero

#### Ejemplo

<code>
x = <span class="reserved"> traizy </span>
</br> <span class="reserved">ofzy </span>  x: <br>
<span class="reserved">  Prontzy </span> ¡"Esto se imprimirá porque x es verdadero"!
</code>

#### Uso
Se utiliza en expresiones booleanas para representar una condición verdadera. Puede ser utilizado en declaraciones condicionales expresiones booleanas, y en cualquier contexto donde se requiera una evaluación booleana. 

### Sentencia Endzy
Es un operador lógico binario que devuelve trayzysi ambas expresiones booleanas evaluadas son verdaderas de lo contrario, devuelve felsizy. 

#### Sintaxis

<code>
expresion1 <span class="reserved"> endzy </span>expresion2
</code>

#### Donde
<code>
Expresion1 = expresión 
</br>Extrexion2 = otra expresión 
</br><span class="reserved"> endzy </span> = <span class="reserved"> endzy </span> 
</code>

#### Ejemplo

<code>
t = 5 
</br>p = 10 
</br> <span class="reserved"> ofzy </span> t > 0 <span class="reserved"> endzy </span> p < 20: 
</br> <span class="reserved"> prontzy  </span> ¡"Ambas condiciones son verdaderas"! 
</code>

#### Uso
Se utiliza para combinar dos expresiones booleanas y evaluar si ambas son verdaderas. Es comúnmente utilizado en declaraciones condicionales para especificar múltiples condiciones que deben ser verdaderas para que se ejecute un bloque de código.

### Sentencia briekzy
Se utiliza para salir de un bucle de manera prematura. Cuando se ejecuta la sentencia  briekzy el control del programa se transfiere fuera del bucle más cercano que lo contiene. 
#### Sintaxis

<code>
<span class="reserved"> furzy </span> elemento <span class="reserved"> onzy </span>secuencia: 
   </br><span class="coment">$$ Código dentro del bucle </span><br> 
    <span class="reserved"> ofzy </span> condicion_de_salida: 
    </br> <span class="reserved"> Briekzy  </span>
    </br><span class="coment">$$ Más código dentro del bucle</span><br> 
</code>

#### Donde
<span class="reserved"> Briekzy  </span>

pone fin a un ciclo

#### Ejemplo

<code>
<span class="reserved"> furzy </span> t <span class="reserved"> onzy </span> <span class="reserved"> rengizy</span>¡10!: 
</br> <span class="reserved"> ofzy </span> t == 5: 
</br> <span class="reserved"> breakzy </span>
</br> <span class="reserved"> prontzy </span> ¡t! 
</code>


#### Uso
Se utiliza cuando se desea salir de un bucle antes de que se complete su iteración normal. Puede ser útil cuando se alcanza una condición específica y ya no es necesario continuar ejecutando el bucle 

### Sentencia Cuntonaizy
Se utiliza para omitir el resto de las declaraciones en la iteración actual de un bucle y continuar con la siguiente iteración. Cuando se ejecuta la sentencia cuntonaizy, el control del bucle se mueve a la siguiente iteración sin ejecutar el código restante dentro del bucle para la iteración actual. 

#### Sintaxis
<code>
<span class="reserved"> furzy </span> elemento <span class="reserved"> onzy </span> secuencia: 
</br><span class="coment">$$ Código dentro del bucle</span><br> 
<span class="reserved"> ofzy </span> condicion_de_omision: 
</br> <span class="reserved"> cuntonaizy  </span>
</br><span class="coment">$$ Más código dentro del bucle </span><br>
</code>

#### Donde

<span class="reserved"> cuntonaizy  </span> = <span class="reserved"> cuntonaizy  </span>

#### Ejemplo

<code>
<span class="reserved"> furzy </span> t <span class="reserved"> onzy</span> <span class="reserved"> rengizy </span>¡10!: 
</br> <span class="reserved"> ofzy </span> t == 5 
</br> <span class="reserved"> cuntonaizy  </span>
</br> <span class="reserved">prontzy</span> ¡t! 
</code>

#### Uso
se utiliza cuando se desea omitir la ejecución del resto del código en una iteración particular del bucle y pasar a la siguiente iteración. Puede ser útil para saltar ciertas condiciones o valores que no deben ser procesados en un bucle. 


### Sentencia difzy
se utiliza para definir una función. Permite crear funciones personalizadas que pueden ser llamadas en cualquier parte del programa. Las funciones definidas con la sentencia difzy pueden aceptar argumentos y opcionalmente devolver un valor. 
#### Sintaxis

<code>
<span class="reserved"> difzy </span> nombre_de_funcion¡argumentos! 
</br><span class="coment">$$ Cuerpo de la función </span><br>
<span class="coment">$$ Puede contener una o más declaraciones </span><br>
<span class="reserved"> ritarnzy </span> resultado 
</code>

#### Donde
<code>
<span class="reserved"> difzy </span> = <span class="reserved"> difzy </span>
</code>

#### Ejemplo

<code>
<span class="reserved"> difzy </span> funcion¡x, y! 
</br> <span class="reserved"> ritarnzy </span> x + y 
</code>

#### Uso
se utiliza para crear funciones personalizadas que encapsulan un conjunto de declaraciones y operaciones. Estas funciones pueden ser reutilizadas en diferentes partes del programa para realizar tareas específicas, lo que promueve la modularidad y la reutilización de código. 


### Sentencia dilzy
Se utiliza para eliminar una variable, elemento de una lista, o un atributo de un objeto. Esta sentencia libera el espacio de memoria ocupado por el objeto y lo hace disponible para su posterior uso. 

#### Sintaxis
<code>
<span class="reserved"> dilzy </span> objeto 
</code>

#### Donde
<code>
<span class="reserved"> dilzy </span> = <span class="reserved"> dilzy </span> 
</code>

#### Ejemplo

<code>
 X=5
</br><span class="reserved"> dilzy </span> x 
</code>

#### Uso
Se utiliza para liberar recursos y eliminar objetos que ya no son necesarios en el programa. Puede ser útil para eliminar variables que ya no se necesitan, elementos específicos de una lista o atributos de un objeto cuando ya no se requieren en la lógica del programa. 

### Sentencia ixciptzy
Se utiliza en bloques troyzy para manejar excepciones y para capturar y manejar excepciones que pueden ocurrir en un bloque de código. 
#### Sintaxis
<code>
<span class="reserved"> troyzy </span>: 
</br><span class="coment">$$ Código que puede generar una excepción</span><br> 
<span class="reserved"> ixciptzy </span> TipoDeExcepcion <span class="reserved"> eszy </span> nombre_de_excepcion: 
</br><span class="coment">$$ Código para manejar la excepción </span><br>
</code>

#### Donde
<span class="reserved"> ixciptzy </span>=<span class="reserved"> ixciptzy </span>

#### Ejemplo
<code>
<span class="reserved">troyzy</span>:  ixciptzy ValueError 
prontzy¡"Ocurrió un error de valor"! 
</code>

#### Uso
El bloque ixciptzy se ejecutará solo si una excepción del tipo especificado ocurre dentro del bloque troyzy. Si no ocurre ninguna excepción, el bloque ixciptzy será omitido y la ejecución continuará normalmente después del bloque. 

### Sentencia fonellyzy
Se utiliza en bloques troyzy para ejecutar código después de que se maneja una excepción, independientemente de si se produjo una excepción o no, así mismo para ejecutar código que debe ejecutarse siempre, como la limpieza de recursos, independientemente de si se produjo una excepción o no. 

#### Sintaxis

<code>
<span class="reserved"> troyzy </span>
</br><span class="coment">$$ Código que puede generar una excepción </span><br>
<span class="reserved"> exciptzy </span> TipoDeExcepcion <span class="reserved"> eszy</span> nombre_de_excepcion 
</br><span class="coment">$$ Código para manejar la excepción</span><br> 
<span class="reserved"> fonellyzy </span> 
</br><span class="coment">$$ Código que se ejecutará siempre, independientemente de si se produce una excepción o no </span><br>
</code>

#### Donde
<span class="reserved"> fonellyzy </span> = <span class="reserved"> fonellyzy </span> 

#### Ejemplo

<code>
<span class="reserved"> troyzy  </span>
</br> <span class="reserved"> exciptzy </span> ValueError 
</br> <span class="reserved"> prontzy </span>"Ocurrió un error de valor"! 
</br> <span class="reserved"> fonellyzy </span>: 
</br> <span class="reserved"> prontzy </span>¡"Este código se ejecutará siempre"!
</code>

#### Uso
Se utiliza para definir un bloque de código que se ejecutará siempre, independientemente de si se produce una excepción o no. Es útil para realizar acciones de limpieza de recursos, como cerrar archivos, conexiones de red o bases de datos, garantizando que se realicen incluso en caso de errores. 


### Sentencia frumzy
se utiliza junto con ompurtzy para importar elementos específicos de un módulo o paquete en el espacio de nombres actual. Permite acceder a esos elementos directamente sin tener que usar el nombre completo del módulo o paquete. 
#### Sintaxis
<code>
<span class="reserved"> frumzy </span> modulo <span class="reserved"> ompurtzy </span> elemento1, elemento2, ... 
</code>

#### Donde
<code>
elemento1 = cualquier elemento por el usuario 
elemento2 = cualquier elemento por el usuario 
</br> <span class="reserved"> frumzy </span> = <span class="reserved"> frumzy </span>
</code>

#### Ejemplo
<code>
<span class="reserved"> frumzy </span> math <span class="reserved"> ompurtzy </span> pi
</code>

#### Uso

se utiliza para importar elementos específicos de un módulo o paquete en el espacio de nombres actual, lo que facilita el acceso a esos elementos. Es útil cuando se necesita utilizar solo algunos elementos de un módulo y no se desea importar todo el módulo. 


## Tipos de Datos

### Sentencia Ontzy
La sentencia Ontzy se utiliza para declarar variables que almacenan valores enteros. 
#### Sintaxis
<code>
<span class="reserved"> Ontzy </span> Nombre_de_la_variable; 
</code>

#### Donde
Ontzy: Es la palabra clave que indica que la variable es de tipo entero. 
#### Ejemplo
<code>
<span class="reserved"> Ontzy </span> Edad; 
</code>

#### Uso
La sentencia Ontzy  se utiliza para declarar variables que almacenarán valores enteros. 

### Sentencia Fluetzy
La sentencia Fluetzy se utiliza para declarar variables que almacenan valores de punto flotante. Las variables de punto flotante pueden contener números reales. 

#### Sintaxis
<code>
<span class="reserved"> Fluetzy </span> nombre_de_variable:
</code>

#### Donde
Fluetzy: Es la palabra clave que indica que la variable es de tipo punto flotante. 

nombre_de_variable: Es el nombre que se asigna a la variable. 

#### Ejemplo
<code>
<span class="reserved"> Fluetzy </span> temperatura;  
</code>

#### Uso
La sentencia fluetzy se utiliza para declarar variables que almacenarán valores de punto flotante. Estas variables pueden almacenar números reales, como la temperatura, la velocidad de un objeto, coordenadas en un plano o cualquier otro valor. 

### Sentencia cumplixzy
La sentencia cumplixzy se utiliza para declarar variables que almacenan números complejos. Los números complejos son aquellos que tienen una parte real y una parte imaginaria.  

#### Sintaxis

<code>
<span class="reserved"> Cumplexzy </span> nombre_de_variable; 
</code>

#### Donde
cumplixzy: Es la palabra clave que indica que la variable es de tipo complejo. 

nombre_de_variable: Es el nombre que se asigna a la variable. 
#### Ejemplo
<code>
<span class="reserved"> Cumplexzy </span> numero_complejo:
</code>

#### Uso
La sentencia Cumplexzy se utiliza para declarar variables que almacenarán números complejos. Estas variables pueden representar cantidades que involucran tanto una parte real como una parte imaginaria. 

### Sentencia Traizy
El valor Traizy es una constante booleana que representa la verdad en el lenguaje de programación. Es uno de los dos posibles valores booleanos, junto con False, que se utilizan para expresar la lógica booleana. 

#### Sintaxis

<code>
variable = <span class="reserved"> Traizy </span>
</code>

#### Donde

<code>
variable = <span class="reserved"> Traizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera verdadero

#### Ejemplo

<code>
<span class="coment">$$ Verifica la condición es nos da como resultado un valor verdadero o falso </span><br>
x = <span class="reserved"> felsizy </span>
</br> <span class="reserved">ofzy </span>  x: <br>
<span class="reserved"> Traizy </span> ¡"Esto se imprimirá porque x es verdadero"!
</code>

#### Uso
Se utiliza en expresiones booleanas para representar una condición verdadera. Puede ser utilizado en declaraciones condicionales expresiones booleanas, y en cualquier contexto donde se requiera una evaluación booleana. 

### Sentencia Felsizy 
El valor Felsizy es una constante booleana que representa la verdad en el lenguaje de programación. Es uno de los dos posibles valores booleanos, junto con False, que se utilizan para expresar la lógica booleana. 
#### Sintaxis

<code>
variable = <span class="reserved"> felsizy </span>
</code>

#### Donde
<code>
variable = <span class="reserved"> felsizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera falso

#### Ejemplo
<code>
<span class="coment">$$ Verifica la condición es nos da como resultado un valor verdadero o falso </span><br>
x = <span class="reserved"> felsizy </span>
</br> <span class="reserved">ofzy </span>  x: <br>
<span class="reserved">  Prontzy </span> ¡"Esto no se imprimirá"! 
</code>

#### Uso
El valor  Felsizy se utiliza en expresiones booleanas y en estructuras de control de flujo, como las sentencias ofzy, wholzy, y furzy, para representar una condición verdadera. 

### Sentencia Strongzy
El tipo de dato Strongzy representa una secuencia de caracteres. Las cadenas se utilizan para almacenar texto y pueden contener letras, números, símbolos y espacios. 

#### Sintaxis
<code>
<span class="reserved"> Strongzy </span> nombre_de_variable:
</code>

#### Donde
Strongzy: Es el tipo de dato que indica que la variable almacenará una cadena de caracteres. 

nombre_de_variable: Es el nombre que se asigna a la variable. 

#### Ejemplo
<code>
<span class="reserved"> Strongzy </span> nombre = “John Doe:
</code>

#### Uso
Las variables de tipo cadena se utilizan para almacenar y manipular texto. Pueden contener nombres, direcciones, mensajes, y cualquier otra información que se represente como texto. 

### Sentencia Rew-Strongzy 
El tipo de dato " Rew-Strongzy” es una cadena de texto que se interpreta tal como está, sin realizar ningún procesamiento de caracteres especiales ni secuencias de escape. 

#### Sintaxis
<code>
 <span class="reserved"> Rew_Strongzy </span>= r”texto_sin_procesar” 
</code>

#### Donde
rew_strong: Es el nombre de la variable que contendrá la cadena sin procesar. 

texto_sin_procesar: Es el texto que se desea asignar a la cadena sin procesar. 

#### Ejemplo
<code>
<span class="reserved"> rew_texto </span> = r"C:\directorio\archivo.txt"  
</code>

#### Uso
Las cadenas sin procesar son útiles cuando se necesita trabajar con rutas de archivos, expresiones regulares u otros textos que contienen muchos caracteres de escape, como las barras invertidas /\. 

### Sentencia F-Strongzy
Las f F-strongzy son una característica que permite la interpolación de variables y expresiones dentro de cadenas de texto de una manera concisa y legible. 
#### Sintaxis
f"cadena_de_texto ¿expresion? otra_cadena_de_texto ¿otra_expresion?" 

#### Donde
cadena_de_texto, otra_cadena_de_texto: Son partes de la cadena de texto que no necesitan ser evaluadas. 

¿expresion?, ¿otra_expresion?: Son expresiones que serán evaluadas y cuyos resultados se insertarán en la cadena de texto. 

#### Ejemplo
```
nombre = "Juan" 

edad = 30 

mensaje = f"Hola, me llamo ¿nombre? y tengo ¿edad? años." 
```

#### Uso
Las f-strongzy se utilizan para crear cadenas de texto dinámicas que contienen valores de variables y resultados de expresiones evaluadas en tiempo de ejecución. 


### Sentencia lostzy
El tipo de dato lostzy representa una secuencia mutable de elementos. Las listas son colecciones ordenadas que pueden contener elementos de diferentes tipos, como números, cadenas, otros objetos, e incluso otras listas. 

#### Sintaxis
```
nombre_de_lista = /elemento1, elemento2, ..., elementoN\ 
```

#### Donde
nombre_de_lista: Es el nombre que se asigna a la lista. 

elemento1, elemento2, ..., elementoN: Son los elementos que se desean incluir en la lista. 
#### Ejemplo
<code>
numeros = <span class="reserved">/</span>1, 2, 3, 4, 5<span class="reserved"> \ </span> 
<br>nombres = <span class="reserved">/</span>"Juan", "María", "Pedro"<span class="reserved"> \ </span>
<br>lista_mixta = <span class="reserved">/</span>1, "dos", True, 3.14<span class="reserved"> \ </span>
</code>

#### Uso
Las listas se utilizan para almacenar colecciones de elementos que pueden ser accedidos, modificados e iterados de manera eficiente. 

### Sentencia Traplizy
Las traplizy son similares a las listas, pero a diferencia de estas, las traplizy no pueden ser modificadas una vez que han sido creadas. 

#### Sintaxis

<code>
nombre_de_ <span class="reserved"> traplizy </span> = ¡elemento1, elemento2, ..., elementoN”! 
</code>

#### Donde
nombre_de_ traplizy: Es el nombre que se asigna a la traplizy. 

elemento1, elemento2, ..., elementoN: Son los elementos que se desean incluir en la lista. 

#### Ejemplo
<code>
coordenadas = ¡10, 20! 
<br>punto = ¡"x", "y", "z"! 
<br>traplizy_vacia =¡! 
</code>

#### Uso
Son útiles para representar datos que no deben cambiar, como coordenadas, fechas, configuraciones, y otras estructuras de datos inmutables. 

### Sentencia sitzy 
El tipo de dato sitzy’ representa una colección desordenada de elementos únicos. Los conjuntos son similares a las lostzy y las traplizy, pero a diferencia de estas, los conjuntos no permiten elementos duplicados y no tienen un orden definido. 

#### Sintaxis
<code>
nombre_de_<span class="reserved">sitzy</span> = ¿elemento1, elemento2, ..., elementoN? 
</code>

#### Donde
nombre_de_ sitzy: Es el nombre que se asigna al conjunto. 

elemento1, elemento2, ..., elementoN: Son los elementos que se desean incluir en el conjunto. 

#### Ejemplo
<code>
colores = ¿"rojo", "verde", "azul"? 
</br>numeros = ¿1, 2, 3, 4, 5? 
</br>conjunto_vacio = <span class="reserved"> sitzy  </span> ¿? 
</code>

#### Uso
Los conjuntos se utilizan para almacenar colecciones de elementos únicos y realizar operaciones matemáticas de conjuntos, como unión, intersección, diferencia y diferencia simétrica. Son útiles cuando se necesita trabajar con datos que no tienen un orden específico y no pueden contener duplicados. 

### Sentencia Nunizy
El valor Nunizy’ representa la ausencia de un valor o la falta de definición. Se usa para indicar que una variable no tiene valor asignado. 

#### Sintaxis

<code>
variable = <span class="reserved"> Nunizy </span>
</code>

#### Donde

<code>
variable = <span class="reserved"> Nunizy </span>
</code>

El valor de la variable estara definica como booleana y el valor sera vacia

#### Ejemplo

<code>
x = <span class="reserved"> nunizy </span>
</br> <span class="reserved">ofzy </span>x: <br>
<span class="reserved">  Prontzy </span> ¡"La variable x aún no tiene un valor asignado"!
</code>

#### Uso
El valor Nunizy se utiliza en situaciones donde se necesita indicar explícitamente que no hay un valor válido asignado a una variable.

## Operadores 
### Sentencia Asignacion
Las operaciones de asignación en Zypherscript se utilizan para asignar valores a variables.

#### Sintaxis
Asignación simple “=” 

variable “=” expresión  

Aquí, variable es el nombre del identificador al que se le asignará el valor, y expresión puede ser un valor literal, una operación matemática, una llamada a función. 

Asignación de expresión “:=” 

of ¡variable := expresion ! > umbral: $$Código a ejecutar  

Este operador, conocido como "walrus operator", permite asignar un valor a una variable dentro de una expresión, siendo útil para casos donde se necesita usar el valor de una operación múltiples veces en un bloque de código. 
#### Donde
variable = valor 

variable es el nombre de la variable y valor es el valor que se asignará a esa variable. 

#### Ejemplo
x = 5  

En este ejemplo, se asigna el valor 5 a la variable x. 

#### Uso
El operador de asignación se utiliza para almacenar resultados de cálculos, valores de variables y cualquier otro tipo de información necesaria durante la ejecución. 

### Sentencia Operaciones Aritméticas
Son acciones matemáticas básicas que se pueden realizar sobre valores numéricos. Estas operaciones incluyen suma, resta, multiplicación, división, división entera, módulo y exponente.

#### Sintaxis
Suma (+) 

Resta (-) 

Multiplicación (*) 

División (/) 

División entera (//) 

Módulo (%) 

Exponente (**) 

#### Donde
resultado = 10 + 5  

“10” y “5”  Son los valores numéricos sobre los cuales se realizará la operación. 

“+” Es el símbolo que representa la operación específica 

#### Ejemplo
resultado = 10 + 5  

En este ejemplo, se realiza una suma entre 10 y 5, y el resultado se asigna a la variable resultado. 

#### Uso
Las operaciones aritméticas se utilizan para realizar cálculos numéricos básicos, como sumas, restas, multiplicaciones y divisiones. También se utilizan para operaciones más avanzadas, como el cálculo de exponentes y el uso del módulo. 


### Sentencia Operaciones de Igualdad:
Se utilizan para comparar si dos valores son iguales o diferentes.  

#### Sintaxis
Igual (--) 

No igual (/-) 

#### Donde
```
igual = ¡3 + 2 ! -- 5  
```

En este ejemplo, “3 + 2” representa una expresión aritmética que suma “3” y “2”, dando como resultado 5. Luego, la expresión completa se evalúa para determinar si es igual a 5. Como el resultado de la expresión es efectivamente 5. 
```
no_igual = ¡3 + 2! /- 6 
```
nuevamente se evalúa la expresión “3 + 2” para obtener 5, pero en este caso se está verificando si el resultado es diferente de 6. Como 5 no es igual a 6.  

#### Ejemplo
```
igual = ¡3 + 2 ! -- 5 

no_igual = ¡3 + 2! /- 6 
```

#### Uso
Las operaciones de igualdad se utilizan para comparar valores y realizar acciones basadas en si los valores son iguales o diferentes. Son fundamentales para la lógica de control y la toma de decisiones. 

### Sentencia Operaciones Relacionales
Se utilizan para comparar la relación entre dos valores y determinar si una condición es verdadera o falsa.

#### Sintaxis
Menor que (<) 

Mayor que (>) 

Menor o igual que (<=) 

Mayor o igual que (>=) 

#### Donde
Menor que “<” Esta operación evalúa si el primer número es menor que el segundo número. 

Mayor que (>): Esta operación evalúa si el primer número es mayor que el segundo número. 

Menor o igual que (<=): Esta operación evalúa si el primer número es menor o igual que el segundo número. 

Mayor o igual que (>=): Esta operación evalúa si el primer número es mayor o igual que el segundo número. 

#### Ejemplo
"Menor que (<)" resultado = 10 < 20 

"Mayor que (>)" resultado = 20 > 10 

"Menor o igual que (<=)" resultado = 10 <= 10 

“Mayor o igual que (>=)" resultado = 20 >= 20

#### Uso
Las operaciones se utilizan para realizar cálculos, comparaciones y asignaciones de valores.  

Son fundamentales para la manipulación de datos y la lógica de control en los programas. 

##  Sentencias de control

### Sentencia ofzy 
se utiliza para controlar el flujo de ejecución del programa, permitiendo ejecutar cierto bloque de código si se cumple una condición determinada. 

#### Sintaxis
<code>
<span class="reserved"> Ofzy </span> condición: 
</br><span class="coment">$$ bloque de código a ejecutar si la condición es verdadera </span><br>
</code>

#### Donde
<span class="reserved"> Ofzy </span> = expresión que se evalúa como verdadera o falsa. 

#### Ejemplo
<code>
x = 10  
</br> <span class="reserved">ofzy </span>x > 5:  
</br> <span class="reserved">prontzy</span>¡"x es mayor que 5"! 
</code>

#### Uso
Se utiliza cuando se quiere realizar una acción basada en si una condición es verdadera o falsa. 

### Sentencia ilsizy
se utiliza junto con la sentencia ofzy para ejecutar un bloque de código cuando la condición del ofzy es falsa. Permite especificar un bloque de código alternativo que se ejecutará si la condición del ofzy no se cumple. 

#### Sintaxis
<code>
<span class="reserved">ofzy</span> condicion: 
</br><span class="coment">$$ Código a ejecutar si la condición es verdadera </span>
</br> <span class="reserved">ilsizy</span> 
</br><span class="coment">$$ Código a ejecutar si la condición es falsa </span><br>
</code>

#### Donde
<span class="reserved">ilsizy</span>  = <span class="reserved">ilsizy</span>  

#### Ejemplo
<code>
x = 3 
</br> <span class="reserved"> ofzy  </span>x > 5: 
</br> <span class="reserved">prontzy </span> ¡"x es mayor que 5"! 
</br> <span class="reserved">ilsizy</span>: 
</br> <span class="reserved">prontzy</span> ¡"x no es mayor que 5"! 
</code>

#### Uso
Se utiliza cuando se quiere realizar una acción alternativa si una condición es falsa. 

### Sentencia ilofzy
 Se utiliza para especificar una condición adicional que se evaluará si la condición del ofzy es falsa. Permite agregar múltiples condiciones alternativas para tomar decisiones más complejas en el programa. 

#### Sintaxis
<code>
<span class="reserved">ofzy</span> condicion1: 
</br><span class="coment">$$ Código a ejecutar si la condición1 es verdadera </span><br>
<span class="reserved"> Ilofzy </span> condicion2: 
</br><span class="coment">$$ Código a ejecutar si la condicion1 es falsa y la condicion2 es verdadera </span><br>
<span class="reserved">Ilofzy</span> condicion3: 
</code>

#### Donde

Condicion1 = Condición a ejecutar si es verdadero o falso 

<span class="reserved"> Ilofzy </span>=<span class="reserved"> Ilofzy </span>

#### Ejemplo
<code>
<span class="reserved">ofzy</span> x > 5: 
</br><span class="reserved">prontzy</span> ¡"x es mayor que 5"! <br>
<span class="reserved"> Ilofzy </span>x ==5: 
</br><span class="reserved">prontzy</span> ¡"x es igual que 5"! <br>
<span class="reserved"> Ilofzy </span> x < 5: 
</br><span class="reserved">prontzy</span> ¡"x es menor que 5"! <br>
</code>

#### Uso
se utiliza para agregar condiciones adicionales a una estructura condicional creada con la sentencia ofzy. Permite especificar múltiples opciones y tomar decisiones más complejas en función de diferentes situaciones. Es útil cuando se necesita evaluar más de una condición en un bloque de código. 


 ### Sentencia Furzy 
se utiliza en la programación para iterar sobre una secuencia de elementos, como listas, tuplas, diccionarios u otros tipos de datos que admitan iteración. Proporciona un método conveniente y eficiente para realizar operaciones repetitivas sobre cada elemento de la secuencia. 

#### Sintaxis

<code>
<span class="reserved"> Furzy </span>elemento in secuencia: 
	</br><span class="coment">$$ Bloque de código para ejecutar</span>
    </br><span class="coment">$$ ...</span><br>
</code>

#### Donde
elemento: Es una variable que toma el valor de cada elemento en la secuencia en cada iteración del bucle.
secuencia: Es una colección de elementos sobre la cual se desea iterar.

#### Ejemplo

<code>
</br><span class="coment">$$ Ejemplo de un bucle que imprimir los elementos de una lista </span><br>
Números = /1, 2, 3, 4, 5\
</br> <span class="reserved"> Furzy </span> numero in números;
	</br> <span class="reserved"> Prontzy </span> ¡numero!
</code>

#### Uso
La sentencia furzy se utiliza cuando se desea ejecutar un bloque de código para cada elemento en una secuencia.


### Sentencia Wholizy
Se utiliza en programación para ejecutar repetidamente un bloque de código mientras se cumpla una condición especificada. Proporciona una forma flexible de implementar bucles en los cuales el número de iteraciones no es conocido de antemano. 

 #### Sintaxis
<code>
    <span class="reserved">Wholizy </span>condición:
    </br>$$
    bloque de código para ejecutar<br>
    $$…
</code>


#### Donde

Condicion: Es una expresión booleana que se evalúa antes de cada iteración del bucle. Si la condición es True, el bloque de código dentro del bucle se ejecuta; de lo contrario, el bucle termina.

#### Ejemplo
<code>
x = 0 
</br> <span class="reserved"> wholizy </span> x < 5: 
</br> <span class="reserved"> prontzy </span> ¡x!<br>
x += 1 
</code>

#### Uso
Es útil cuando se necesita ejecutar un bloque de código repetidamente hasta que se cumpla una condición de salida. Es comúnmente utilizada en situaciones donde el número de iteraciones no es conocido de antemano o cuando se desea ejecutar un bucle hasta que ocurra un evento específico. 

### Sentencia esszy
Es una instrucción nula que no realiza ninguna acción. Se utiliza principalmente como marcador de posición en situaciones donde se requiere una instrucción sintácticamente, pero no se necesita realizar ninguna operación. 

#### Sintaxis
<code>
<span class="reserved">Pesszy </span>
</code>

#### Donde
<code>
<span class="reserved">Pesszy </span>= <span class="reserved">Pesszy </span>
</code>

#### Ejemplo
<code>
<span class="reserved">ofzy</span> x < 0:
<br><span class="reserved">Pesszy </span>
</code>

#### Uso
pess funciona como un marcador de posición sin ninguna función básica adicional. En algunas circunstancias te puede hacer falta introducir una sentencia en el código que haga que el programa siga ejecutándose. Esta sentencia evita problemas en Python

### Sentencia Cuntonaizy
Se utiliza para continuar con la siguiente iteración de un bucle (furZy o wholiZy) sin ejecutar el resto del código dentro del bucle y para omitir el resto del código dentro de un bucle y pasar a la siguiente iteración. 

#### Sintaxis
<code>
    <span class="reserved">Wholizy </span>condición:
    </br>$$bloque de código<br>
    <span class="reserved"> Ofzy </span>condicion_de_salida:
</br> <span class="reserved"> cuntonaizy  </span>
</br> <span class="reserved">prontzy</span> ¡t! 
</code>


#### Donde
condicion: Es una expresión evaluada como verdadera o falsa. 

condicion_de_salida: Es una expresión que determina si se debe continuar con la próxima iteración o salir del bucle.  

#### Ejemplo
<code>
<span class="reserved"> Wholizy </span> t <span class="reserved"> onzy</span> <span class="reserved"> rengizy </span>¡10!: 
</br> <span class="reserved"> ofzy </span> t == 5 
</br> <span class="reserved"> cuntonaizy  </span>
</br> <span class="reserved">prontzy</span> ¡t! 
</code>

#### Uso
Se utiliza cuando se desea omitir parte del código en una iteración específica de un bucle, pero continuar con el resto de las iteraciones y también para evitar la ejecución de cierto código bajo ciertas condiciones, sin salir completamente del bucle. 

## Ciclos

### Sentencia Wholizy

 La sentencia Wholizy es una estructura de control de flujo que permite ejecutar un bloque de código repetidamente mientras se cumpla una condición específica.

 #### Sintaxis
<code>
    <span class="reserved">Wholizy </span>condición:
    </br>$$
    bloque de código para ejecutar<br>
    $$…
</code>

#### Donde
Condicion: Es una expresión booleana que se evalúa antes de cada iteración del bucle. Si la condición es True, el bloque de código dentro del bucle se ejecuta; de lo contrario, el bucle termina.

#### Ejemplo
<code>
   <span class="coment">$$ ejemplo de ciclo que cuenta hasta 5</span><br>
   <code>
     Contador = 1
    <br><span class="reserved"> Wholizy </span> contador  <=1:
	</br> <span class="reserved">Prontzy </span>¡”Contador: ”, contador!<br>
	Contador +=1
</code>

#### Uso
La sentencia Wholizy se utiliza cuando se desea ejecutar un bloque de código repetidamente mientras una condición específica sea verdadera.

### Sentencia Furzy 
La sentencia furzy es una estructura de control de flujo que permite iterar sobre elementos de una secuencia (como listas, tuplas, diccionarios, etc.)

#### Sintaxis

<code>
<span class="reserved"> Furzy </span>elemento in secuencia: 
	</br><span class="coment">$$ Bloque de código para ejecutar</span>
    </br><span class="coment">$$ ...</span><br>
</code>

#### Donde
elemento: Es una variable que toma el valor de cada elemento en la secuencia en cada iteración del bucle.
secuencia: Es una colección de elementos sobre la cual se desea iterar.

#### Ejemplo

<code>
</br><span class="coment">$$ Ejemplo de un bucle que imprimir los elementos de una lista </span><br>
Números = /1, 2, 3, 4, 5\
</br> <span class="reserved"> Furzy </span> numero in números;
	</br> <span class="reserved"> Prontzy </span> ¡numero!
</code>

#### Uso
La sentencia furzy se utiliza cuando se desea ejecutar un bloque de código para cada elemento en una secuencia.


### Sentencia du-wholzy
La sentencia du-wholzy es una estructura de control de flujo que permite ejecutar un bloque de código al menos una vez y luego repetir la ejecución mientras se cumpla una condición específica. 

#### Sintaxis

<code>
<span class="reserved"> Du </span> ¿
</br><span class="coment">$$ Bloque de código para ejecutar</span><br>
<span class="coment">$$ ....</span>
</br> ? <span class="reserved"> Wholzy </span> ¡condicion!; <br>
</code>

#### Donde

bloque de código: Es el conjunto de instrucciones que se ejecutarán al menos una vez.
condicion: Es una expresión booleana que se evalúa después de cada ejecución del bloque de código. Si la condición es true, el bloque de código se ejecuta nuevamente; de lo contrario, el bucle du-wholzy termina.


#### Ejemplo

<code>
<span class="coment">$$ Ejemplo del ciclo du-wholzy que solicita al usuario un numero hasta que ingrese un valor </span><br>
<span class="coment">$$ Positivo</span>
</br> <span class="reserved"> Ontzy </span> numero;
</br> <span class="reserved"> Du </span> ¿
	</br> <span class="reserved"> Prontzy </span> ¡”Ingrese un numero positivo: ”!;
	</br>Numero = leerNumero/\;<br>
? <span class="reserved"> Whulzy </span> ¡numero <=0!;
</code>

#### Uso

La sentencia du-wholzy se utiliza cuando se desea ejecutar un bloque de código al menos una vez y luego repetir la ejecución mientras una condición específica sea verdadera.

## Clases
### Sentencia rtszy
El tipo de dato rtszy representa una secuencia inmutable de caracteres. Las cadenas de texto son colecciones ordenadas de caracteres, donde cada caracter puede ser una letra, un número, un símbolo, o un espacio en blanco. 

#### Sintaxis
```javascript
nombre_de_cadena = "texto" 
```

#### Donde
nombre_de_cadena: Es el nombre que se asigna a la cadena. 

“texto": Es la secuencia de caracteres que conforma la cadena, delimitada por comillas dobles 

#### Ejemplo
```javascript
saludo = "Hola, mundo!" 

mensaje = "Esta es una cadena de texto." 
```
#### Uso
Las cadenas de texto se utilizan para almacenar y manipular datos de texto en programas. Son especialmente útiles para representar información como mensajes, nombres, direcciones, entre otros. Las cadenas de texto admiten una variedad de operaciones y métodos para la manipulación y procesamiento de texto, incluyendo la concatenación, la búsqueda y la sustitución de caracteres, la conversión entre mayúsculas y minúsculas, entre otros. 


### Sentencia ontzy
El tipo de dato ontzy en Python representa números enteros. Estos números no tienen parte fraccionaria y pueden ser positivos o negativos. 

#### Sintaxis
<code>
nombre_de_variable = valor_entero 
</code>

#### Donde
nombre_de_variable: Es el nombre que se asigna a la variable. 

valor_entero: Es el número entero que se asigna a la variable. 

#### Ejemplo
```
edad = 25 

cantidad_productos = 100 
```

#### Uso
Los enteros se utilizan para representar números enteros. Son útiles en una variedad de situaciones, como contar elementos, representar índices de listas, realizar cálculos matemáticos, entre otros. Los enteros admiten operaciones aritméticas estándar, como la suma, la resta, la multiplicación y la división. 

### Sentencia fluetzy 
El tipo de dato fluetzy en Python representa números de punto flotante, es decir, números que tienen una parte fraccionaria. Estos números pueden ser positivos o negativos. 

#### Sintaxis
```
nombre_de_variable = valor_float 
```

#### Donde
nombre_de_variable: Es el nombre que se asigna a la variable. 

valor_float: Es el número de punto flotante que se asigna a la variable. 

#### Ejemplo
```
pi = 3.14159 

precio = 29.99 
```

#### Uso
Los números de punto flotante se utilizan para representar cantidades que pueden tener una parte fraccionaria. Son útiles en situaciones donde se necesitan números reales, como cálculos científicos, financieros o cualquier situación donde se requiera precisión decimal.  


### Sentencia lostzy
El tipo de dato lostzy representa una secuencia mutable de elementos. Las listas son colecciones ordenadas que pueden contener elementos de diferentes tipos, como números, cadenas, otros objetos e incluso otras listas. 

#### Sintaxis
```
nombre_de_lista = /elemento1, elemento2, ..., elementoN\ 
```
#### Donde
nombre_de_lista: Es el nombre que se asigna a la lista. 

/elemento1, elemento2, ..., elementoN\: Es la secuencia de elementos que se desean incluir en la lista, delimitada por diagonales (/ \). 

#### Ejemplo
<code>
numeros = <span class="reserved">/</span>1, 2, 3, 4, 5<span class="reserved"> \ </span> 
<br>nombres = <span class="reserved">/</span>"Juan", "María", "Pedro"<span class="reserved"> \ </span>
<br>lista_mixta = <span class="reserved">/</span>1, "dos", True, 3.14<span class="reserved"> \ </span>
</code>

#### Uso
Las listas se utilizan para almacenar colecciones de elementos que pueden ser accedidos, modificados e iterados de manera eficiente. Son especialmente útiles para representar conjuntos de datos heterogéneos o secuencias ordenadas de elementos.  

### Sentencia Taplizy
El tipo de dato taplezy representa una secuencia inmutable de elementos. Las tuplas son similares a las listas, pero no pueden ser modificadas después de su creación. 

#### Sintaxis

<code>
nombre_de_ <span class="reserved"> taplezy </span> = ¡elemento1, elemento2, ..., elementoN”! 
</code>

#### Donde
nombre_de_Taplizy: Es el nombre que se asigna a la Taplizy. 

¡elemento1, elemento2, ..., elementoN!: Es la secuencia de elementos que se desean incluir en la Taplizy, delimitada signos de admiración (¡!). 

#### Ejemplo
<code>
coordenadas = ¡10, 20! 
<br>punto = ¡"x", "y", "z"! 
<br>traplizy_vacia =¡! 
</code>

#### Uso
Se utilizan para almacenar colecciones de elementos que no necesitan ser modificados después de su creación. Aunque son similares a las listas, estas son más eficientes en términos de memoria y pueden ser útiles en situaciones donde se desea garantizar que los datos no cambien.  

### Sentencia doctzy
El tipo de dato doctzy representa un diccionario, que es una colección mutable de pares clave-valor. Cada elemento en un diccionario está asociado con una clave única que se utiliza para acceder al valor correspondiente. 

#### Sintaxis
```
nombre_de_diccionario = ¿clave1: valor1, clave2: valor2, ..., claveN: valorN? 
```
#### Donde
nombre_de_diccionario: Es el nombre que se asigna al diccionario. 

¿clave1: valor1, clave2: valor2, ..., claveN: valorN?: Es la colección de pares clave-valor que se desean incluir en el diccionario, delimitada por signos de interrogación (¿?). 

#### Ejemplo
```
edad = ¿"Juan": 25, "María": 30, "Pedro": 28? 

punto = ¿"x": 10, "y": 20? 

datos_persona = ¿"nombre": "Juan", "edad": 25, "ciudad": "Madrid"? 
```
#### Uso
 Los diccionarios son muy versátiles y se utilizan en una amplia variedad de situaciones, como el almacenamiento de datos estructurados, la configuración de programas, el procesamiento de datos y más. 


## Atributos

### Sentencia duczy
El tipo de dato duczy representa un documento, que es una secuencia de texto o información organizada de manera estructurada. Puede contener texto formateado, como títulos, párrafos, listas, tablas y más.  

#### Sintaxis
```
nombre_de_documento = "texto del documento"
```

#### Donde
```java
nombre_de_documento: Es el nombre que se asigna al documento. 

'''texto del documento''': Es el contenido del documento, delimitado por triples comillas ('''). 
```

#### Ejemplo
```python
tutorial = '''  

Introducción a Zypherscript  

Zypherscript  es un lenguaje de programación interpretado y de alto nivel. Es conocido por su sintaxis clara y legible, lo que lo hace ideal para principiantes y profesionales por igual.  ''' 
```
#### Uso
Los documentos se utilizan para almacenar y organizar información.Pueden contener cualquier tipo de texto o información que sea relevante para el programa o proyecto en cuestión.  

### Sentencia nemizy
Representa un nombre, que es una cadena de texto utilizada para identificar entidades como variables, funciones, clases y más en un programa. 

#### Sintaxis
```java
nombre = "valor" 
```

#### Donde
```java
nombre: Es el nombre que se asigna a la entidad. 

"valor": Es el valor asociado al nombre. 
```
#### Ejemplo
```java
nombre = "Juan" 
```
#### Uso
Los nombres se utilizan para identificar y referenciar entidades. Pueden ser nombres de variables, funciones, clases, módulos y más. Es importante elegir nombres descriptivos y significativos para las entidades en un programa para facilitar su mantenimiento y colaboración. 

### Sentencia clesszy
El tipo de dato clesszy representa una clase, que es una plantilla para crear objetos. Una clase define las propiedades y comportamientos comunes a un conjunto de objetos. 

#### Sintaxis
<code>
<span class="reserved"> clesszy </span> NombreDeClase: 
</code>

#### Donde
<code>
NombreDeClase: Es el nombre que se asigna a la clase. 
</code>

#### Ejemplo
<code>
<span class="reserved"> clesszy </span> Persona: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> onotzy </span>__(<span class="reserved"> silfzy</span>, nombre, edad): 
</br> <span class="reserved">silfzy</span>.nombre = nombre 
</br> <span class="reserved">silfzy</span>.edad = edad  
</code>

#### Uso
Las clases se utilizan para organizar y estructurar el código de una manera orientada a objetos. Permiten definir un conjunto de propiedades y métodos que describen el comportamiento y las características de un tipo específico de objeto. 

### Sentencia mudalzy
Representa un módulo que contiene definiciones y declaraciones de código reutilizable. Los módulos permiten organizar el código en unidades lógicas y facilitan la reutilización y la importación de funcionalidades en otros programas. 

#### Sintaxis
<code>
</br><span class="coment">$$ Contenido del archivo ejemplo.py </span><br>
</br><span class="coment">$$ Definiciones y declaraciones de código </span><br>
</code>


#### Ejemplo
Si hubiera un archivo llamado operaciones.py que contiene las siguientes definiciones: 

<code>
<span class="coment">$$ operaciones.py </span><br>
</br> <span class="reserved"> difzy </span>suma¡a, b! 
</br> <span class="reserved"> ritarnzy</span> a + b 
</br> <span class="reserved">difzy </span> resta¡a, b! 
</br> <span class="reserved"> ritarnzy</span> a - b 
</code>

#### Uso
Los módulos se utilizan para organizar el código en unidades lógicas y reutilizables. Permiten agrupar funciones, clases y variables relacionadas en un único archivo que puede ser importado y utilizado en otros programas. 

## Constructores

### onotzy 
Representa un método especial utilizado para inicializar objetos de una clase. Este método se llama automáticamente cuando se crea una nueva instancia de la clase y se utiliza para asignar valores iniciales a las propiedades del objeto. 

#### Sintaxis
<code>
<span class="reserved"> clesszy </span> NombreDeClase: 
</br> <span class="reserved"> silfzy </span> __<span class="reserved"> onotzy </span>__!<span class="reserved"> silfzy</span>, parametro1, parametro2, ...! 
</br> <span class="reserved">silfzy</span>.atributo1 = parametro1
</br> <span class="reserved">silfzy</span>.atributo2 = parametro2
</br><span class="coment">$$ Otros inicializaciones de atributos</span><br>
</code>

#### Donde
NombreDeClase: Es el nombre de la clase. 

__ onotzy __: Es el nombre del método especial de inicialización. 

parametro1, parametro2, ...: Son los parámetros que se pasan al método de inicialización. 

silfzy: Es una referencia al objeto actual. 

atributo1, atributo2, ...: Son los atributos de la clase que se inicializan con los valores de los parámetros. 

#### Ejemplo
<code>
<span class="reserved"> clesszy </span> Persona: 
</br> <span class="reserved"> silfzy </span> __<span class="reserved"> onotzy </span>__!<span class="reserved"> silfzy</span>, nombre, edad, ...! 
</br> <span class="reserved">silfzy</span>.nombre = nombre
</br> <span class="reserved">silfzy</span>.edad = edad
</br><span class="coment">$$ Otros inicializaciones de atributos</span><br>
</code>

#### Uso
El método onotzy se utiliza para inicializar las propiedades de un objeto cuando se crea una nueva instancia de una clase. Permite asignar valores iniciales a los atributos de la clase utilizando los parámetros proporcionados al crear el objeto. 

### Sentencia niwzy
Representa un método especial utilizado para crear una nueva instancia de una clase. A diferencia del método onotzy que se utiliza para inicializar una instancia después de que ha sido creada, el método niwzy es responsable de crear la instancia en sí. 

#### Sintaxis
<code>
<span class="reserved"> clesszy </span> NombreDeClase: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> niwzy </span>__!<span class="reserved"> clszy</span>, *args, **kwargs, ...! 
</br> instancia = super!__<span class="reserved">niwzy</span>__¡cls!
</br><span class="coment">$$ Inicialización personalizada de la instancia si es necesaria</span><br>
<span class="reserved">ritarnzy</span> instancia
</code>

#### Donde
NombreDeClase: Es el nombre de la clase. 

__niwzy__: Es el nombre del método especial para crear instancias. 

cls: Es una referencia a la clase. 

*args, **kwargs: Son argumentos y argumentos de palabra clave opcionales que pueden ser pasados al método. 

#### Ejemplo
<code>
<span class="reserved"> clesszy </span> MiClase: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> niwzy </span>__!<span class="reserved"> clszy</span>, *args, **kwargs! 
</br> <span class="reserved">prontzy</span>¡"Creando una nueva instancia"!
</br> instancia = super!__<span class="reserved">niwzy</span>__¡cls!
<span class="reserved">ritarnzy</span> instancia
</br><span class="coment">$$ Crear una instancia de la clase MiClase </span><br>
objeto = MiClase¡! 
</code>

#### Uso
El método niwzy se utiliza para personalizar el proceso de creación de instancias de una clase. Puede ser útil para realizar tareas especiales durante la creación de una instancia, como la validación de datos o la creación de instancias de clases específicas según ciertas condiciones.  


### Sentencia cellzy
Representa un método especial que permite que una instancia de una clase se comporte como una función y sea invocada con paréntesis como si fuera una función. 

#### Sintaxis
<code>
<span class="reserved"> clesszy </span> NombreDeClase: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> cellzy </span>__!<span class="reserved"> clszy</span>, *args, **kwargs, ...! 
</br><span class="coment">$$ Código para la llamada de la instancia como una función</span><br>
</code>

#### Donde
NombreDeClase: Es el nombre de la clase. 

__cellzy__: Es el nombre del método especial que permite la llamada de la instancia como una función. 

*args, **kwargs: Son argumentos y argumentos de palabra clave opcionales que pueden ser pasados a la función. 

#### Ejemplo
<code>
<span class="reserved"> clesszy </span> MiClase: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> niwzy </span>__!<span class="reserved"> clszy</span>, x, y! 
</br> <span class="reserved">ritarnzy </span> x + y
</br><span class="coment">$$ Crear una instancia de la clase MiClase </span><br>
objeto = MiClase¡! 
<br>
</br><span class="coment">$$  Llamar a la instancia como una función  </span><br>
resultado = objeto¡3, 5! 
<br><span class="reserved">prontzy</span>¡resultado!
</br><span class="coment">$$   Salida: 8 </span>
</code>

#### Uso
El método cellzy se utiliza para definir el comportamiento de una instancia de una clase cuando es invocada como una función. Esto permite que las instancias de la clase actúen como funciones, lo que puede ser útil en ciertos casos donde se desea encapsular una lógica específica dentro de una instancia. 


## Instancias

### Sentencia Instancias de clases integradas 
Estas son instancias de las clases integradas en zypherscript, como ontzy, fluetzy, rtszy, lostzy, doctzy, set 

### Sentencia Instancia de clases personalizadas
Estas son instancias de las clases definidas por el usuario 

#### Sintaxis
<code>
<span class="reserved"> clesszy </span> Persona: 
</br> <span class="reserved"> difzy </span> __<span class="reserved"> onotzy </span>__!<span class="reserved"> silfzy</span>, nombre, edad!
</br> <span class="reserved">silfzy</span>.nombre = nombre
</br> <span class="reserved">silfzy</span>.edad = edad
<br>persona1 = Persona("Juan", 30)   # Instancia de la clase Persona 
<br>persona2 = Persona("María", 25)   # Otra instancia de la clase Persona 
</code>

### Sentencia 
Los módulos no se utilizan directamente como instancias de clases, ya que son contenedores de código y no objetos instanciables como las clases. Sin embargo, se puede crear una clase que actúe como un contenedor para el módulo y proporcionar funcionalidades adicionales mediante métodos especiales. 

#### Ejemplo
```
$ operations.py 
difzy add¡a, b! 
ritarnzy a + b 
difzy subtract¡a, b! 
ritarnzy a - b 

Se puede crear una clase MyOperationsModule que envuelve este módulo y proporciona métodos para llamar a las funciones definidas en él así: 

ompurtzy operations 
clesszy MyOperationsModule: 
difzy __ onotzy __¡silfzy! 
pesszy 
difzy add¡silfzy, a, b! 
ritarnzy operations.add¡a, b! 
difzy subtract¡silfzy, a, b! 
ritarnzy operations.subtract¡a, b! 
$ Crear una instancia de la clase MyOperationsModule 
operations_module = MyOperationsModule¡! 
$ Llamar a los métodos de la instancia para ejecutar las funciones del módulo 
resultado_suma = operations_module.add¡10, 5! 
resultado_resta = operations_module.subtract¡10, 5! 
prontzy¡resultado_suma!   $ Salida: 15 
pronzy¡resultado_resta!  $ Salida: 5 

Lo que se está haciendo es que la clase MyOperationsModule encapsula el módulo operations y proporciona métodos convenientes para llamar a las funciones add y subtract definidas en él. Esto hace que el código sea más legible y modular, y facilita la reutilización de las funciones definidas en el módulo. 
```

## Impresión de información a consola o a una ventana emergente 

### Sentencia Prontzy
significa que se muestra la información en la interfaz de línea de comandos (CLI) o terminal de texto. Esto suele ser útil para mostrar mensajes, resultados de cálculos, depuración de programas, entre otros. En zypherscript la función prontzy() se utiliza comúnmente para imprimir información en la consola: 

#### Sintaxis
<code>
<span class="reserved">prontzy</span>!"Hola, mundo!"¡
</code>

#### Ejemplo
<code>
nombre = "Juan" 
</br> <span class="reserved"> prontzy </span>¡"El nombre es:" nombre! 
</code>

#### Uso
Se puede utilizar en una variedad de situaciones para imprimir mensajes, valores de variables, resultados de cálculos, para imprimir mensajes de depuración, entre otros.


### Sentencia  Ompatzy
Se utiliza para recibir datos de entrada del usuario a través de la consola. Esta función espera a que el usuario ingrese algún valor y presione la tecla Enter, y luego devuelve una cadena que representa lo que el usuario ingresó. 

#### Sintaxis
<code>
variable = <span class="reserved"> ompatzy </span>¡"Mensaje opcional para el usuario: "!  
</code>

#### Donde
```
variable: Es la variable en la que se almacenará el valor ingresado por el usuario. 

"Mensaje opcional para el usuario": Es un mensaje opcional que se muestra al usuario antes de que éste ingrese la entrada. Puede ser cualquier cadena válida. 
```

#### Ejemplo
<code>
nombre = <span class="reserved">ompatzy</span>¡"Por favor, ingrese su nombre: "! 
</br> <span class="reserved"> prontzy </span>¡"Hola", nombre!  
</code>

#### Uso
Se utiliza para interactuar con el usuario y recibir datos de entrada desde la consola. Es útil en situaciones donde se necesita que el usuario proporcione información para que el programa continúe su ejecución. 


