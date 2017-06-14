# Ejercicios del Meetup 1

## Ejercicio 1
**Transformando una lista CSV**
**Ejercicio transformación**

El objetivo de este ejercicio es abrir un archivo de texto CSV y transformarlo hasta obtener un listado de ciudades. Partimos de un archivo extenso de datos y lo vamos reduciendo con cada función que aplicamos.

Puedes obtener una lista mas completa en: https://www.uscitieslist.org/

1. Abrir una consola de terminal
2. Abrir el “Interactive Shell de Elixir” ejecutando el comando: iex
3. Cargar lista de ciudades utilizando pattern matching

{:ok, archivo} = File.read(“<< Directorio >>/us-cities-sample.csv")

El texto del archivo se carga en la variable “archivo”

2. Transformamos la lista tomando como primer input la variable “archivo”. Recordemos que podemos anidar funciones con el pipe “|>” y la función de la derecha recibe como primer parámetro el resultado de la función de la izquierda. Puedes ampliar detalles sobre el pipe “|>” en este url: https://elixir-lang.org/getting-started/enumerables-and-streams.html#the-pipe-operator

Los pasos para transformar la lista CSV son
1. Separamos cada línea del archivo
2. Selecionamos la primeras 10 líneas
3. Iteramos en cada una de las líneas y la separamos por comas
4. Extraemos solo el segundo campo de cada lista

Ejecuta los siguientes comandos en una consola de terminal:

1. Abre el “Interactive Shell de Elixir” ejecutando el comando: iex
2. Ejecuta lo siguiente:

archivo
|> String.split("\n")
|> Enum.take(10)
|> Enum.map(fn line -> String.split(line, ",") end)
|> Enum.map(fn sline -> Enum.at(sline, 1) end)

El resultado es una lista con el nombre de 10 ciudades
