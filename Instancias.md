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