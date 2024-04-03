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
#### Sintaxis
#### Donde
#### Ejemplo
#### Uso

## Declaración de variables
### Declaración básica
En Zypherscript, las variables no necesitan ser declaradas explícitamente con un tipo. La asignación de un valor a un identificador lo convierte automáticamente en una variable.  
#### Sintaxis
#### Donde
#### Ejemplo
```
x = 10
nombre = "ZypherScript User" 
```
#### Uso

### Tipos Implicitos
 El tipo de la variable es inferido por el valor asignado y puede cambiar si se le asigna un valor de un tipo diferente. 
#### Sintaxis
#### Donde
#### Ejemplo

```
x = 10      // x es un entero 
x = "Hola"  // x es ahora una cadena 
```
#### Uso

### 3.3
#### Sintaxis
Zypherscript permite la declaración múltiple de variables en una única línea. 
#### Donde
#### Ejemplo
```
a, b, c = 5, 6.7, "Texto" 
```
#### Uso

### 3.4
#### Sintaxis
Las constantes en Zypherscript se declaran con un prefijo especial y no pueden ser modificadas después de su inicialización. 
#### Donde
#### Ejemplo
<code>
   <span class="coment">$$ Definir una constante</span>
    MAXIMO_INTENTOS = 5 
    </br><span class="coment">$$ Usar la constante en el código</span><br>
    intentos = 0 
   </br> <span class="reserved"> Whilizy </span> intentos < MAXIMO_INTENTOS:
   </br><span class="coment">$$ Aquí agregarías la lógica para lo que intentas hacer intentos += 1</span><br>
   <span class="coment">$$ Verificar si se alcanzó el máximo de intentos</span>
   </br> <span class="reserved"> Ofzy </span> intentos == MAXIMO_INTENTOS:
   </br> <span class="reserved"> Prontzy </span> ("Se alcanzó el número máximo de intentos") 
</code>


#### Uso




## Ciclos

### Sentencia Wholizy

 La sentencia Wholizy es una estructura de control de flujo que permite ejecutar un bloque de código repetidamente mientras se cumpla una condición específica.


 #### Sintaxis

<style>

    .coment {
        color: gray;        
    }
    .reserved {
        color: green; /* Cambia el color a tu preferencia */
    }

    .condicional{
        color: red;
    }

    .llave{
        color: red;
    }
</style>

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
   </br><span class="coment">$$ ejemplo de ciclo que cuenta hasta 5</span><br>
   <code>
     Contador = 1
    <span class="reserved"> Wholizy </span> contador  <=1:
	</br> <span class="reserved">Prontzy </span>¡”Contador: ”, contador!<br>
	Contador +=1
</code>

#### Uso
La sentencia Wholizy se utiliza cuando se desea ejecutar un bloque de código repetidamente mientras una condición específica sea verdadera.

 