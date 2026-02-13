# Parte 2 – Ejercicio Algorítmico

## Problema

Dado un arreglo de números enteros, encontrar:

- El segundo número mayor
- El segundo número menor

### Restricciones

- El arreglo debe recorrerse una sola vez.
- No se permite ordenar el arreglo.

---

## Pseudocódigo

INICIO

Leer arreglo A

Si tamaño de A < 2 entonces
    Mostrar "El arreglo debe tener al menos 2 elementos"
    Terminar
FinSi

mayor ← -∞
segundoMayor ← -∞
menor ← +∞
segundoMenor ← +∞

Para cada elemento x en A hacer

    // Actualizar mayor y segundo mayor
    Si x > mayor entonces
        segundoMayor ← mayor
        mayor ← x
    Sino si x > segundoMayor Y x ≠ mayor entonces
        segundoMayor ← x
    FinSi

    // Actualizar menor y segundo menor
    Si x < menor entonces
        segundoMenor ← menor
        menor ← x
    Sino si x < segundoMenor Y x ≠ menor entonces
        segundoMenor ← x
    FinSi

FinPara

Mostrar "Segundo mayor: ", segundoMayor
Mostrar "Segundo menor: ", segundoMenor

FIN

---

## Explicación

El algoritmo recorre el arreglo una sola vez.
Durante el recorrido mantiene cuatro variables:

- mayor
- segundoMayor
- menor
- segundoMenor

Cada vez que se analiza un elemento, se actualizan estas variables según corresponda.

No se ordena el arreglo y no se utiliza memoria adicional significativa.

---

## Análisis de Complejidad

### Complejidad Temporal

O(n)

Porque el arreglo se recorre una sola vez.

### Complejidad Espacial

O(1)

Porque solo se utilizan cuatro variables adicionales.