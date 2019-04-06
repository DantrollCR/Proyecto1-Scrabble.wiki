## Utilizando una librería de manejo de json: `https://github.com/nlohmann/json`

### Comparación de palabras:

Un algorimto desarrollado fue el de comparacion de palabras, el cual recibirá una palabra, la cual comparara con otra palabra localizada en un archivo json, la funcionalidad del mismo es abrir el json y buscar si la palabra introducida se encuentra en el diccionario de palabras del scrable.



### Gererar Json/Lista:
Tomando como base un Json el algoritmo se encarga de analizar cada letra encontrada en el archivo y aregegarla como atributo en un nuevo nodo de una Lista, esta lista será retornada a la hora que finalice el código, para asi poder manipular la lista y generar la matriz en los clientes.

Y viceversa a la hora de recibir una lista, se genera un Json a partir de la misma.