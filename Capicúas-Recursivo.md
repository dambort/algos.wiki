### Problema: Escriba una función recursiva para determinar si un número entero es capicúa (palindromo).

**Ejemplos:**
1. Si num = 14541, Retorna: true; El número es capicúa.

2. Si num = 12322, Retorna: false; El número no es capicúa.

### Idea del algoritmo:
* Se calcula la cantidad de dígitos del numero ingresado.
* Se extrae el último dígito del número y se multiplica por la cantidad de dígitos.
* Luego, de forma recursiva, se le suma el valor retornado por la misma función con el resto de dígitos como parámetros.
* Cuando la función recibe como parámetro un número de un dígito retorna el mismo.
* Se compara el número ingresado con el número generado (el reverso).
* Se retorna un valor booleano dependiendo del resultado obtenido.

### Código
Disponible en [Enciclopedia Algoritmos C++](https://github.com/dambort/algos/blob/master/capicuas-recursivo.cpp)

### Ejemplo de uso
Disponible en [ejemplo capicúas recursivo](https://github.com/dambort/algos/blob/master/demo-capicuas-recursivo.cpp)

**Complejidad:** -

### En Ideone
Ver código y ejecución en línea en [-]

### Problemas en sitios jueces que sobre números capicúa.
- 

Colaborador autor del artículo: 

- https://es.wikipedia.org/wiki/Capic%C3%BAa