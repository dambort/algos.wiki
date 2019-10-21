### Problema: Dado un número n, se desea averiguar si este es primo o no.

**Ejemplos:**
1. Si n = 16. 
 Salida = El número 16 no es Primo.

2. Si n = 19.
 Salida = El número 19 es Primo.

### Idea del algoritmo:
Un número va a ser primo si solo es divisible enteramente por 1 y por si mismo. Aplicando este concepto, vamos a recorrer
todos los números en el intervalo [2,n] para verificar si el numero es divisible por alguno de ellos.

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/esPrimo-lineal.cpp)

### Ejemplo de uso
Disponible en [primo lineal](https://github.com/dambort/algos/blob/master/demo-esPrimo-lineal.cpp)

**Complejidad:** O(n)

### Problemas en sitios jueces:
omegaUp: [Números Primos](https://omegaup.com/arena/problem/Numeros-primos#problems) 

Spoj: [PRIME1 - Prime Generator](https://www.spoj.com/problems/PRIME1/)

Uri: [Prime Number](https://www.urionlinejudge.com.br/judge/es/problems/view/1165), [Super Primes: Engage!](https://www.urionlinejudge.com.br/judge/es/problems/view/2674)