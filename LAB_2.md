# Sprawozdanie 
Pakiet **anro2** zawiera w sobie model manipulatora zadany w drugim laboratorium.

## Uruchomienie
* Aby zobaczyć model statyczny należy uruchomić komendę
> `$ roslaunch anro2 launch_static.launch`
* a model dynamiczny 
>`$ roslaunch anro2 launch_dynamic.launch`
* W pakiecie znajduje też się plik konwertujący zadane parametry na parametry xyz i rpy. Aby go uruchomić, należy wpisać w katalogu workspace'a
>`$ catkin_make`

>`$ ./devel/lib/anro2/dhtoURDF`

## Komunikacja
* Statyczny
![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/rosgraph.png)
***
* Dynamiczny
![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/rosgraph2.png)
***