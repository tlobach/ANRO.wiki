# Sprawozdanie
Zadanie polegało na utworzeniu dwóch węzłów ```NON_KDL``` i ```KDL```,które umożliwiają rozwiązanie prostej kinematyki manipulatora.
Pakiet ```anro3``` zawiera w sobie pliki żródłowe:
* src/NON_KDL.cpp -plik zawierający kod do rozwiązywania prostej kinematyki bez KDL
* src/KDL.cpp - plik zawierający kod do rozwiązania prostej kinematyki z KDL
* urdf/launch_non_kdl.launch i urdf/launch_kdl.launch 
- Uruchamia robotic_state_publisher, pobierając parametry z pliku dynamic_robot.urdf i pokazuje model tego manipulatora w ```rviz``` oraz uruchamia potrzebne usługi.
* 
