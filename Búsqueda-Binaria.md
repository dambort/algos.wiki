(artículo en construcción)

### Problema: dado un vector V de n elementos ordenado, escriba una función para buscar un elemento dado x en el vector V.

**Ejemplos:**
1. Si V[ ] = {1, 2, 5, 3, 8, 7, 10}
        x = 8;
Salida: 4
El elemento x está presente en la posición 4

2. Si V[ ] = {1, 2, 5, 3, 8, 7, 10}
        x = 9; 
Salida: -1
El elemento x no está presente en V[ ]

### Idea del algoritmo:
Se recorre el vector desde el elemento de la izquierda de V[ ] hacia la derecha, comparando cada elemento con x
Si se lo encuentra se retorna la posición de x}
Si se llega al final del vector y no se lo encontró, se retorna -1, como valor que indica que x no se encuentra en el vector.

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/busqueda-lineal.cpp)

### Ejemplo de uso
Disponible en [ejemplo búsqueda lineal](https://github.com/dambort/algos/blob/master/demo-busqueda-lineal.cpp)

### Complejidad: O(N)

### En Ideone
Ver código y ejecución en línea en [Búsqueda Lineal en Ideone](https://ideone.com/mAybUZ)

### Problemas en sitios jueces que se pueden resolver con búsqueda lineal de un elemento en un vector.
- 

### Recursos Relacionados con Búsqueda Binaria
https://es.wikipedia.org/wiki/B%C3%BAsqueda_binaria

**Colaborador autor del artículo:** Daniel Ambort

**Fecha última modificación:** 26 de setiembre de 2019