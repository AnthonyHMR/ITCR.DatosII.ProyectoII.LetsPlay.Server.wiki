# Algoritmo de _backtracking_ : <br/>
Se implementa un algoritmo de búsqueda recursiva en una matriz binaria de 63x42, donde los ceros representan un jugador, es decir, un obstáculo para el camino del balón y los unos son caminos libres. 
La matriz se recorre desde un punto inicial que es la posición del jugador en turno y tiene como destino el marco del equipo rival. El algoritmo revisa los bloques vecinos al jugador en turno y avanza conforme hay casillas disponibles hasta encontrar la meta, luego de explorar todos los posibles caminos elige el más corto y lo guarda en la matriz que guarda el camino. <br/>
Métodos: <br/>
`isSafe(x, y)`: _boolean _ que retorna _true_ si se puede visitar un bloque de la matriz y _false_ si esa posición de la matriz ya fue visitada o es un obstáculo.<br/>
`isValid(x, y)`: _boolean_ que retorna _true_ si las coordenadas (x, y) están dentro de los márgenes de la matriz, _false_ sino. <br/>
`findShortestPath(xstart, ystart, xend, yend, distance)`: método que recorre la matriz entre dos puntos dados para encontrar cuál es el camino más corto hacia la meta.