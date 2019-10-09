### Problema: 
Dado un arreglo desordenado de números, hallar el arreglo ordenado.


### Ejemplos:
Entrada: 1 -20 1998 0 42; Salida: -20 0 1 42 1998

### Idea del algoritmo:
1.Se divide el arreglo en dos arreglos. Se repite este paso hasta que se obtienen arreglos de un solo elemento.

2.Se hace merge de los arreglos resultantes, en el orden en el que se fueron obteniendo. Este paso se repite hasta obtener el arreglo inicial pero ordenado.

### Código:
Disponible en [Merge Sort](https://github.com/dambort/algos/blob/master/merge-sort.cpp).

### Ejemplo de uso:
Disponible en [ejemplo Merge Sort](https://github.com/dambort/algos/blob/master/demo-merge-sort.cpp).

### Explicación animada:
En GeeksforGeeks: [Merge Sort](https://www.geeksforgeeks.org/merge-sort/)

### Complejidad: 
La complejidad del algoritmo de ordenamiento Merge Sort es O(N log N)).

### Problemas en sitios jueces:
omegaUp: [Merge Sorter](https://omegaup.com/arena/problem/Merge-Sorter#problems)