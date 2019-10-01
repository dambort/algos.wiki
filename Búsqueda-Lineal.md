### Problema: .Dada 2 matrices de distintos tamaños, realice un algoritmo que resuelva el producto de ambas matrices, teniendo en cuenta la propiedad para poder realizar el producto

**Ejemplos:**
1. Si Fila1 = 3, Columna1 = 2, Fila2 = 3, Columna2 = 4.
Salida: "Las matrices no cumplen con los requisitos para realizar el producto."
2. Si Fila1 = 4, Columna1 = 2, Fila2 = 2, Columna2 = 3. Se ingresan los valores de las 2 matrices:
Matriz1: 
`1 1 
1 1
1 1
1 1`

Matriz2: 
Salida:- 2 2 2
       - 2 2 2
       - 2 2 2
       - 2 2 2 
### Idea del algoritmo:
Se recorre el vector desde el elemento de la izquierda de V[ ] hacia la derecha, comparando cada elemento con x
Si se lo encuentra se retorna la posición de x}
Si se llega al final del vector y no se lo encontró, se retorna -1, como valor que indica que x no se encuentra en el vector.

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/busqueda-lineal.cpp)

### Ejemplo de uso
Disponible en [ejemplo búsqueda lineal](https://github.com/dambort/algos/blob/master/demo-busqueda-lineal.cpp)

**Complejidad:** O(n)

### En Ideone
Ver código y ejecución en línea en [Búsqueda Lineal en Ideone](https://ideone.com/mAybUZ)

### Problemas en sitios jueces que se pueden resolver con búsqueda lineal de un elemento en un vector.
- [URI Online Judge - "El más alto y su posición"] (https://www.urionlinejudge.com.br/judge/es/problems/view/1080)
Obs.: Aunque no es necesario usar un vector, se puede resolver fácilmente empleando uno, y la búsqueda lineal.

### Colaborador autor del artículo: Daniel Ambort

