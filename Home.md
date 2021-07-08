Welcome to the ServicioWeb-DuNordMap wiki!

Método: getCercanos
Descripción: Regresa el id de los 5 edificios mas cercanos
Parámetros:
String pos: posición con el siguiente formato “latitud longitud” separados por un espacio, sin comas.
Retorno: 
JSon, con la lista de los id´s de los 5 edificios mas cercanos según su geometría 
[
"CasaBlanca",
"BloqueA",
"BloqueB",
"BloqueD",
"Biblioteca"
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getCercanos?pos=-74.8357453739 11.008877206 

Método: getInformacion
Descripción: Regresa la información de un edificio 
Parámetros:
String id: identificador del edificio del cual se desea obtener información 
Retorno: 
JSon, con la información con la siguiente estructura
{
"informacion":"Etiqueta con información del edificio",
"nombre":"identificador del edificio", 
"foto":"url de la imagen", 
"historia":"historia del edificio",
"departamentos": 
["lista de dpto. asociados al edificio",
"Dpto2",
"Dpto3”],
"tipo":"Los tipos pueden ser ‘salon’, ‘comida’, ‘admin’ "
} 
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getInformacion?id=BloqueA 

Método: getEdificios
Descripción: Regresa la información todos los edificios registrados en el sistema 
Parámetros:
No tiene
Retorno: 
JSon, con una lista de objetos con información de los edificios
[
{
"informacion":"Etiqueta con información del edificio",
"nombre":"identificador del edificio", 
"foto":"url de la imagen", 
"historia":"historia del edificio",
"departamentos": 
["lista de dpto. asociados al edificio",
"Dpto2",
"Dpto3”],
"tipo":"Los tipos pueden ser ‘salon’, ‘comida’, ‘admin’ "
} 
{
…
}
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getEdificios

Método: createTour
Descripción: Permite crear un Tour
Parámetros:
NombreTour: Identificador único para el Tour 
Retorno: 
String: con dos posibles respuestas 
Opción 1: “ya existe un Tour” en el caso de que exista registrado un tour con el mismo identificador
Opción 2: "El Tour Con nombre " + NombreTour + " fue creado" en el caso de que la inserción sea exitosa 
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/createTour?NombreTour=name1

Método: getTours
Descripción: Regresa todos los indicadores de los Tours creados en el sistema
Parámetros:
No tiene 
Retorno: 
JSon, con la siguiente estructura 
[
	“Identificador 1”,
“Identificador 2”,
“…”
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getTours

Método: addToTour
Descripción: Asocia un edificio a un tour creado, los edificios y los tours deben estar creados en el sistema, este método no valida la persistencia de la información, de igual manera es posible adicionar un mismo edificio muchas veces a un Tour.
Parámetros:
Idtour: Identificador del tour
Idedificio: Identificador del edificio
Retorno: 
String, con el siguiente mensaje "El edificio " + idedificio + " se adicionado al Tour " + idtour
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/addToTour?idtour=Primero&idedificio=BloqueA

Método: getTour
Descripción: Regresa un lista de los edificios asociados a un Tour con las respectivas distancias a una posición dada por el usuario.
Parámetros:
Idtour: Identificador del tour
pos: posición con el siguiente formato “latitud longitud” separados por un espacio, sin comas. Esta posición permite calcular la distancia del usuario con los edificios del Tour.
Retorno: 
Json, con una lista de contiene la siguiente estructura
[
[
"BloqueA", identificador del edificio
"0.017841827989015117" distancia dada en kilómetros del punto ingresado por el usuario
],
["BloqueB","0.017928088864627639"]
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getTour?idtour=Primero&pos=-74.8357453739 11.008877206

Método: getMenus
Descripción: Regresa un lista de los platos disponibles dado un lugar de comidas.
Parámetros:
NombreLugar: Nombre del lugar
Retorno: 
Json, con una lista de contiene la siguiente estructura
[
[
"Lomo mostaza y miel  ", // nombre del plato
"3", // día en que se ofrece el plato
"12500" // valor del plato incluido iva
],
[
…
]
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getMenus?NombreLugar=CafeDuNord





Método: getSalas
Descripción: Regresa la lista de las salas con el cupo de disponibilidad 
Parámetros:
No tiene
Retorno: 
Json, con una lista de contiene la siguiente estructura
[
[
"Sala Us. 1. Bloq B 1∞Piso", //descripción de la sala
“40” //disponibilidad
]
,…
]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getSalas


Método: getLugaresComida
Descripción: Regresa la lista con los nombre de los lugares de comida 
Parámetros:
No tiene
Retorno: 
Json, con una lista de contiene la siguiente estructura
["DuNordPlaza","CafeDuNord"]
URL: http://50.63.188.39:8080/HelloWorld/resources/Uninorte/getLugaresComida



