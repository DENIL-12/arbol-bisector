# arbol-bisector
Árbol bisector: inserción y búsqueda por rango y k-NN
# Árbol bisector

Implementación desde cero en Python de un árbol bisector (Bisector Tree)
para buscar elementos por distancia.

## Cómo funciona
Cada nodo interno tiene dos centros. Cada elemento va con su centro más
cercano, y cada centro guarda un radio que cubre todos sus elementos.

## Operaciones
- **Construcción:** elige un centro al azar y el punto más lejano a él.
- **Inserción:** baja por el centro más cercano y actualiza el radio.
- **Range Query:** devuelve los elementos a distancia r o menos de q.
- **k-NN:** devuelve los k elementos más cercanos a q.

## Poda con la desigualdad triangular
Para todo elemento x de una rama: d(q, x) ≥ d(q, c) − R(c).
Si d(q, c) − R(c) > r, la rama se descarta sin revisar sus elementos.

## Ejemplo
Con q = 20 y r = 4, el resultado es {17}.
El cuaderno dibuja el ejemplo como árbol y como conjuntos.

## Cómo ejecutar
Abre `arbol_bisector.ipynb` en Google Colab y ejecuta las celdas en orden.
