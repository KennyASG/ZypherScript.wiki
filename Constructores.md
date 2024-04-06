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