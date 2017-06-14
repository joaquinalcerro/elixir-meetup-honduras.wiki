# Ejercicios del Meetup 1

## Ejercicio 1
### Transformando una lista CSV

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


## Ejercicio 2
### Creación de Aplicación Demo

Ejemplo extraído del libro: The Little Elixir & OTP Guide

Esta aplicación tiene por objeto hacer una consulta API al un sitio web para obtener la temperatura ambiente de una ciudad específica.

Requisito indispensable

1. Entrar al sitio https://openweathermap.org/api y obtener API Key
2. API Key = ??????
3. Modifica los modulos “/weather/lib/weather/worker” y “/weather/lib/weather/proceso” de la siguiente manera:

Busca la función apikey al final de cada archivo y agrega el api key recién obtenido dentro de las comillas.


## Ejercicio 3
### Ejercicio Aplicación Simple -  Sin concurrencia

1. Entra al directorio /weather
2. Abre el “Interactive Shell de Elixir” ejecutando el comando: iex -S mix
3. Utilizar los comandos utilizados en el ejercicio de transformación anterior
3. Agregar al final la siguiente función:

|> Enum.each(cities, fn city -> Weather.Worker.temperature_of(city) |> IO.puts() end)


## Ejercicio 4
### Ejercicio haciendo concurrencia con Task

1. Entra al directorio /weather
2. Abre el “Interactive Shell de Elixir” ejecutando el comando: iex -S mix
3. Guarda la función en la variable tarea:

tarea = Task.async(Weather.Worker, :temperature_of, ["Tegucigalpa"])

4. Ejecuta la tarea con el comando:

Task.await(tarea)

5. Utilizar los comandos utilizados en el ejercicio de transformación anterior y agrega al final la siguiente función:

|> Enum.map(fn(city) -> Task.async(Weather.Worker, :temperature_of, [city]) end) |> Enum.map(fn(tarea) -> IO.puts(Task.await(tarea)) end)


## Ejercicio 5
### Ejercicio Aplicación Simple - Con concurrencia

Para este ejemplo se ha creado una función pmap en el Módulo Parallel. Esta función tiene por objeto ejecutar una función en cada elemento de una lista. La ejecución de la función se hace en un proceso separado.

En este ejercicio cada proceso creado solo ejecuta su función y muere.

1. Entra al directorio /weather
2. Abre el “Interactive Shell de Elixir” ejecutando el comando: iex -S mix
3. Utilizar los comandos utilizados en el ejercicio de transformación anterior
4. Agrega la siguiente función al final:

 |> Weather.Parallel.pmap(&Weather.Worker.temperature_of/1)


## Ejercicio 6
### Ejercicio Aplicación Simple - Con concurrencia - list workers

En este ejercicio creamos 50 procesos distintos los cuales esperan un mensaje para ejecutar su tarea. Estos procesos estarán en ejecución hasta darles de baja de manera manual.

1. Entra al directorio /weather
2. Abre el “Interactive Shell de Elixir” ejecutando el comando: iex -S mix
3. Creamos los 50 procesos y almacenamos cada proceso en una lista:

list_workers = Enum.map(1..50, fn(x) -> spawn_link(Weather.Proceso, :loop, []) end)

4. Utilizar los comandos utilizados en el ejercicio de transformación anterior
5. Agrega la siguiente función al final:

|> Enum.each(fn city -> Enum.at(list_workers, Enum.random(0..49)) |> send({self(), city}) end)

3. Para ver todas las respuestas ejecuta el siguiente comando:

flush()


## Ejercicio 7
### Ejercicio distribución - nodos

El objetivo de este ejercicio es simular la existencia de dos nodos distintos y ejecutar de manera concurrente una tarea o función.

Para lograr lo anterior, se deben desplegar 50 procesos en el nodo que ejecutará la tarea.

1. Entra al directorio /weather
2. Abre una sesión de terminal
3. Abre el “Interactive Shell de Elixir” ejecutando el comando:

iex —sname nodo_uno -S mix

4. Abre otra sesión de terminal
5. Abre el “Interactive Shell de Elixir” ejecutando el comando:

iex —sname nodo_dos -S mix

6. Regresa a la consola del nodo_uno
7. Para mostrar la lista de nodos a los cuales este nodo esta conectado ejecuta este comando:

Node.list

5. Para conectar los nodos

Node.connect :”nodo_xxx@nombrepc”

6. Despleguemos 50 procesos en el nodo 2. Ejecuta el siguiente comando:

Node.spawn(:”node_xxx@nombrepx”, Weather.Proceso, :loop, [])

7. Creamos una lista de todos los procesos y la guardamos en list_workers

list_workers = Enum.map(1..50, fn(x) -> Node.spawn(:"node_dos@Joaquins-MacBook-Air.home.local", Weather.Proceso, :loop, []) end)

8. Cargamos de nuevo el archivo de ciudades

{:ok, archivo} = File.read("<<DIRECTORIO>>/us-cities-sample.csv")

9. Ejecutamos la tarea de manera paralela en el nodo 2.

archivo |> String.split("\n") |> Enum.filter(&String.contains?(&1, "Chicago")) |> Enum.take(40) |> Enum.map(&String.split(&1, ",")) |> Enum.map(&Enum.at(&1, 1)) |> Enum.each(fn city -> Enum.at(list_workers, Enum.random(0..49)) |> send({self(), city}) end)