# Sprawozdanie 
Pakiet **anro2** zawiera w sobie model manipulatora zadany w pracy domowej.

## Uruchomienie
* Aby zobaczyć model statyczny należy uruchomić komendę
> `$ roslaunch anro2 launch_static.launch`
* a model dynamiczny 
>`$ roslaunch anro2 launch_dynamic.launch`
* W pakiecie znajduje też się plik konwertujący zadane parametry na parametry xyz i rpy. Aby go uruchomić, należy wpisać w katalogu workspace'a
>`$ catkin_make`

>`$ ./devel/lib/anro2/dhtoURDF`

## Pliki żródłowe
**urdf/dhtoURDF.cpp**
Plik ten pobiera parametry manipulatora z linii komend, po czym przekształca je na użyteczne parametry i wypisuje je w terminalu. Zastosowano funkcje wzięte z biblioteki KDL.