### Problema: 
Escriba los pasos necesarios para ganar el juego llamado "Torres de Hanoi" siendo n el número de discos.

### Ejemplos:
Entrada:
3
A
B
C

Salida:
Mover el disco 1 desde la barra A a la barra B
Mover el disco 2 desde la barra A a la barra C
Mover el disco 1 desde la barra B a la barra C
Mover el disco 3 desde la barra A a la barra B
Mover el disco 1 desde la barra C a la barra A
Mover el disco 2 desde la barra C a la barra B
Mover el disco 1 desde la barra A a la barra B

### Idea del algoritmo:
1. Se crea un arreglo de tipo booleano de tamaño n+1.
2. Empezando por el número 2, se “tachan” todas las posiciones que sean múltiplos de 2.
2. Esto se realiza asignando el valor 0 a dichas posiciones.
3. Luego, partiendo de la siguiente posición (p) que no tenga asignado valor 0, se 
“tachan” todas las posiciones que sean múltiplos de p. Este paso se realiza mientras 
𝑝≤n.

### Código:
Disponible en 

### Ejemplo de uso:
Disponible en 

### Explicación animada:
En el artículo de GeeksforGeeks: [Program for Tower of Hanoi](https://www.geeksforgeeks.org/c-program-for-tower-of-hanoi/)

### Complejidad: 
La complejidad de la solución recursiva de las Torres de Hanoi es de 2<sup>(n-1)</sup>.

### Problemas en sitios jueces:
omegaUp: [Torres De Hanoi](https://omegaup.com/arena/problem/TDH#problems)