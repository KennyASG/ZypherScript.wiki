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
