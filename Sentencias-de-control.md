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