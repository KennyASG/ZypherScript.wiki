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
