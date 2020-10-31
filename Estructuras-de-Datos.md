## Nodo

Un nodo es un registro que contiene un dato de interés y al menos un puntero para referenciar (apuntar) a otro nodo. 
En este proyecto están implementados bajo el nombre de SongNode y ArtistNode

## Lista Enlazada

Es una lista simple que consiste en una colección lineal de nodos conectados entre sí unidireccionalmente, que guardan un específico tipo de información, estas listas facilitan la programación ya que se puede añadir o remover elementos a este sin que deba crearse un nuevo conjunto de datos, o una nueva reservación de memoria para uno de estos. Se implementaron métodos como append() para añadir elementos al final, clear() para eliminar la lista en su totalidad y get() para tomar los elementos que se encuentran dentro de cada nodo. Para este proyecto las listas se implementaron para guardar arreglos de strings para poder implementar la paginación y así poder guardar los datos en memoria, para poder almacenar la información de los artistas y poder desplegarlos en la interfaz. En este proyecto las listas enlazadas están implementadas bajo el nombre de SongList y ArtistList.