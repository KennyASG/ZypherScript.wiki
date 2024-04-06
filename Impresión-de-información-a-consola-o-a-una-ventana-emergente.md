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
