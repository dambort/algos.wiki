## ### Problema: dado un vector V de n elementos, escriba una función para buscar un elemento dado x en el vector V.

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
`int BusquedaLineal(int vector[], int TL, int x){
    // La funcion retorna -1 si x no se encuentra en el vector
    // en otro caso retorna el valor del subindice donde esta x
    int i=0;
    bool encontrado=false;
    
    while (!encontrado and i<TL)
        if (vector[i] == x)
            encontrado=true;
        else
            i++;

    if (encontrado) return i;
    else return -1;
}
`

### Ejemplo de uso
`#include <iostream>`
`#include <enciclopedia.h>   // acá tiene que estar BusquedaLineal`

`using namespace std;`

`int main(void){`
    `int vector[] = { 2, 3, 4, 10, 40 };`
    `int x = 4;`
    `int TL = sizeof(vector) / sizeof(vector[0]);`
    
    `if (BusquedaLineal(vector, TL, x) == -1)`
        `cout << x << " no se encuentra en el vector";`
    `else`
        `cout << x << " se encuentra en la posicion " << resultado;`
    
    `return 0;`
`}`


**Complejidad:** O(n)
