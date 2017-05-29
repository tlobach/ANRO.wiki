# Sprawozdanie
Zadanie polegało na utworzeniu dwóch węzłów ```jinit```-umożliwiającego interpolację ruchu końcówki robota w przestrzeni operacyjnej i ```oinit```-spełniającego analogiczną funkcję wobec układu współrzędnych niezwiązanego z robotem, dodatkowo interpolując jego orientację.Utworzenie węzłów ```jcmd``` oraz ```ocmd``` służących do zdalnego zadawania parametrów ruchu.
Pakiet ```anro4``` zawiera w sobie pliki żródłowe:
* **src/jint.cpp** -plik zawierający kod umożliwiający interpolację ruchu końcówki robota w przestrzeni operacyjnej.
* **src/jcmd.cpp** -plik zawierający kod  służący do zdalnego zadawania parametrów ruchu.
* **src/oint.cpp** -plik zawierający kod spełniający analogiczną funkcję wobec układu współrzędnych niezwiązanego z robotem, dodatkowo interpolując jego orientację.
* **src/ocmd.cpp** -plik zawierający kod  służący do zdalnego zadawania parametrów ruchu.
***
## Uruchomienie
* Po pierwsze trzeba wejść do folderu ```anro4``` i zbudować projekt
> `$ cd catkin_ws/src/anro4/`

> `$ catkin_make` 
* Po zbudowaniu projektu trzeba wpisać polocenie
> `$ source devel/setup.bash`
* I uruchomiamy pliki:
> `$ roslaunch anro4 jint.launch`

> `$ roslaunch anro4 oint.launch`
***
## Komunikacja
* **Jint**

![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/rosgraph4_lin.png)

* **Oint**

![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/rosgraph4.png)
***