### Problema: dado una base de entrada, una base de salida, y un numero (en la base de entrada) se desea saber el equivalente a ese numero en la base de salida.

**Ejemplos:**
1. Si base de entrada=2, base de salida=10 y numero=101;

Salida: El numero en base 10 es: 5

2. Si base de entrada=10, base de salida=16 y numero=27;

Salida: El numero en base 16 es: 1b

3. Si base de entrada=16, base de salida=8 y numero=2a;

Salida: El numero en base 8 es: 52

### Idea del algoritmo:

* Para pasar de base 10 a otra hay que dividir el numero por la base, concatenando los restos de derecha a izquierda.
* Para pasar de una base a base 10 hay que multiplicar de derecha a izquierda el numero por la base elevada a la "posición" del numero comenzando desde 0.
* Para pasar de una base a otra hay que pasar de la base de entrada a base 10 y luego de base 10 a base de salida  

La función **_"convertir_base()"_** recibe como parámetros un numero, una base de entrada y una base de salida, dependiendo de la base de entrada y salida llama a la función **_"base_a_decimal()"_** o **_"decimal_a_base()"_** para realizar la conversión.

_Si el numero ingresado no pertenese a la base de entrada se mostrara un error y la funcion **_"base_a_decimal()"_** retornara 0_

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/busqueda-lineal.cpp), [Conversión de Bases](https://github.com/dambort/algos/blob/master/conversion-de-bases.cpp)

### Ejemplo de uso
Disponible en [ejemplo conversión de bases](https://github.com/dambort/algos/blob/master/demo-conversion-de-bases.cpp)

**Complejidad:** O(n)

### En Ideone
-

### Problemas en sitios jueces que se pueden resolver con conversión de bases.
- 

Colaborador autor del artículo: 

-