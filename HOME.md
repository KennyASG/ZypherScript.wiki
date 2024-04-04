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

```javascript
nombre_de_variable = valor 
```

#### Donde
```javascript
  nombre_de_variable $$ Es el nombre que se le asigna a la variable

  valor $$ Es el valor que se le asigna a la variable
```

#### Ejemplo

```javascript

 x = 5 
 nombre = "Juan"
 lista = /1, 2, 3 \ 
  $$ En este ejemplo, se declaran tres variables: "x" que almacena un entero, "nombre" que almacena una cadena de texto, y "lista" que almacena una lista de números.

```

#### Uso
Las variables se utilizan para almacenar valores que pueden ser referenciados y manipulados en Zypherscript. Son fundamentales para almacenar datos temporales, resultados de cálculos y cualquier otra información necesaria para la ejecución del programa. 


## Palabras Clave
### Sentencia Felsizy 
Representa el valor booleano falso. Es una de las constantes booleanas predefinidas  y se utiliza para representar la negación o la ausencia de una condición verdadera. 
#### Sintaxis

![image](https://github.com/KennyASG/ZypherScript/assets/103052004/350899ce-f8db-47aa-b7db-74a0a4835f51)

#### Donde

![image](https://github.com/KennyASG/ZypherScript/assets/103052004/63b00ef5-af9b-498e-bb94-510e9abf3491)

El valor de la variable estara definica como booleana y el valor sera falso

#### Ejemplo

![image](https://github.com/KennyASG/ZypherScript/assets/103052004/4b7a3f60-8a7d-463d-9288-f19f4b905ffc)


#### Uso
Se utiliza en expresiones booleanas para representar una condición falsa. Puede ser utilizado en declaraciones condicionales y cualquier contexto donde se requiera una evaluación booleana

### Sentencia Nunizy
Representa la ausencia de un valor definido. Es una constante especial y se utiliza cuando no hay un valor válido para asignar a una variable o cuando se desea indicar explícitamente la ausencia de un valor. 

#### Sintaxis

<code>
variable = <span class="reserved"> felsizy </span>
</code>

#### Donde
#### Ejemplo
#### Uso