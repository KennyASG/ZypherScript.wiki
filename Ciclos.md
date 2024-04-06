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