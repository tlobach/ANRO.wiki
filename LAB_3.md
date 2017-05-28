# Sprawozdanie
Zadanie polegało na utworzeniu dwóch węzłów ```NON_KDL``` i ```KDL```,które umożliwiają rozwiązanie prostej kinematyki manipulatora.
Pakiet ```anro3``` zawiera w sobie pliki żródłowe:
* **src/NON_KDL.cpp** -plik zawierający kod do rozwiązywania prostej kinematyki bez KDL
* **src/KDL.cpp** - plik zawierający kod do rozwiązania prostej kinematyki z KDL
* **launch/launch_non_kdl.launch** i **launch/launch_kdl.launch** **launch/launch_all.launch** - Uruchamiaja robot_state_publisher, pobierając parametry z pliku dynamic_robot.urdf i pokazuje model tego manipulatora w ```rviz``` oraz uruchamia potrzebne usługi.
* **urdf/dynamic_robot.urdf** - plik modelu manipulatora o ruchomych stawach
## Uruchomienie
* Po pierwsze trzeba wejść do folderu ```anro3``` i zbudować projekt
> `$ cd catkin_ws/src/anro3/`

> `$ catkin_make` 
* Po zbudowaniu projektu trzeba wpisać polocenie
> `$ source devel/setup.bash`
* I uruchomiamy pliki:
> `$ roslaunch anro3 launch_non_kdl.launch`

> `$ roslaunch anro3 launch_kdl.launch`

> `$ roslaunch anro3 launch_all.launch`
***
## Komunikacja
![](https://github.com/tlobach/ANRO/blob/master/anro2/graph/rosgraph3.png)
***