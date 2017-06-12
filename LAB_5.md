# Sprawozdanie
Pakiet ```anrolab5``` zawiera w sobie pliki żródłowe:
* **src/ikin.cpp** -plik zawierający kod umożliwiający obliczenie odwrotnego zagadnienia kinematyki na podstawie znanego polozenia koncowki manipulatora.
* **src/oint.cpp** -plik zawierający kod spełniający analogiczną funkcję wobec układu współrzędnych niezwiązanego z robotem, dodatkowo interpolując jego orientację.
* **src/ocmd.cpp** -plik zawierający kod  służący do zdalnego zadawania parametrów ruchu.
***
## Uruchomienie
* Po pierwsze trzeba wejść do folderu ```anrolab5``` i zbudować projekt
> `$ cd catkin_ws/src/anrolab5/`

> `$ catkin_make` 
* Po zbudowaniu projektu trzeba wpisać polocenie
> `$ source devel/setup.bash`
* I uruchomiamy pliki:
> `$ roslaunch anrolab5 ikin.launch`
***
## Komunikacja
![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/lab5.png)