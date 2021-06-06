_Singly Linked List_ : esta lista contiene el grupo de jugadores que son parte del tablero de juego. <br/>
Métodos: <br/>
`Add(data)`: agrega nuevos jugadores al final de la lista. Revisa si la lista está vacía o si hay más de un elemento.  <br/>
`isEmpty()`: retorna `true` si la lista está vacía, sino `false` . <br/>
`getData(index)`. retorna el jugador que esté ubicado en la i-ésima posición en la lista. <br/>
`operator[] (index)`: sobrecarga del operador para que pueda iterar sobre una lista accediendo simplemente con `list[index]` para ubicarse en el elemento deseado. <br/>