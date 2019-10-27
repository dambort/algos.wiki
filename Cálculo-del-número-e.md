El número e es un número irracional famoso, y es uno de los números más importantes en matemáticas.
Se lo suele llamar el número de Euler por Leonhard Euler y es la base de los logaritmos naturales.

Sus primeras cifras son:

2,7182818284590452353602874713527 (y sigue...)

Existen distintas formas de definirlo y calcularlo, a travez de límites, a través del cálculo integral, como serie infinita, como producto infinito, como fracción continua o como límite de una sucesión.

en este caso calcularemos una aproximacion al numero e utilizando dos de sus tantas formas: 

![v1-2](https://wikimedia.org/api/rest_v1/media/math/render/svg/e5879c2aaf9da6ec7531e0d5aae7f8f6b74bbcdb)   que se expande como   ![v1-2](https://wikimedia.org/api/rest_v1/media/math/render/svg/a446d1b3b4dc4e6a49076a0c37906af0a0a4222c)

y

![v2](https://wikimedia.org/api/rest_v1/media/math/render/svg/702ea5dfd4a945753a0a9eb1aca38c5c91fe5ab3)   que se expande como   <b>e = <sup>1<sup>2</sup></sup>/<sub>(2\*1!)</sub> + <sup>2<sup>2</sup></sup>/<sub>(2\*2!)</sub> + <sup>3<sup>2</sup></sup>/<sub>(2\*3!)</sub> + <sup>4<sup>2</sup></sup>/<sub>(2\*4!)</sub> + ....</b>
 

### Problema:
dado un error arbitrario, calcular una aproximación al número

**Ejemplos:**
1. Si x = 1; Salida:<br>
el valor de e utilizando la primer formula es: 2.0000000000<br>
el valor de e utilizando la segunda formula es: 0.0000000000

2. Si x = 10.35; Salida:<br>
el valor de e utilizando la primer formula es: 2.5000000000<br>
el valor de e utilizando la segunda formula es: 2.2500000000

3. Si x = -0.01; Salida:<br>
el valor de e utilizando la primer formula es: 2.7083333333<br>
el valor de e utilizando la segunda formula es: 2.7125000000

4. Si x = 0.0000001; Salida:<br>
el valor de e utilizando la primer formula es: 2.7182818011<br>
el valor de e utilizando la segunda formula es: 2.7182818137

### Idea del algoritmo:
El algoritmo va calculando y sumando los términos de la sucesión hasta que el valor del termino sea menor al valor del error ingresado.

El código también pude editarse para mostrar el valor los términos de las sucesiones.

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/), [cálculo del número e](https://github.com/dambort/algos/blob/master/calcular-numero-e.cpp).

### Ejemplo de uso
Disponible en [ejemplo calcular número e](https://github.com/dambort/algos/blob/master/demo-calcular-numero-e.cpp),

**Complejidad:** -

### En Ideone
-

### Problemas en sitios jueces que se pueden resolver con búsqueda lineal de un elemento en un vector.
* OmegaUp [Número e](https://omegaup.com/arena/problem/Numero-e/#problems)
* OmegaUp: [Número e versión 2](https://omegaup.com/arena/problem/Numero-e-version-2/#problems)

Colaborador del artículo: 

- https://es.wikipedia.org/wiki/N%C3%BAmero_e