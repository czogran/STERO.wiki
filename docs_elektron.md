### DOWNLOADING ENVIRONMENT
[SOURCE OF BELOW INSTRUCTIONS](https://www.robotyka.ia.pw.edu.pl/redmine/projects/sterowania-i-symulacja-robotow-students-wiki/wiki)
``` Ubuntu 18.04
Install ROS Melodic: http://wiki.ros.org/melodic/Installation
Wczytaj plik ustawień setup.bash
   source /opt/ros/melodic/setup.bash

Utwórz katalog do pracy w ramach przedmiotu, np:
   mkdir ~/stero

Przejdź do tego katalogu, np:
   cd ~/stero

Stwórz katalog src i przejdź do tego katalogu:
   mkdir src
   cd src

Pobierz repozytorium swojego zespołu, przykładowo:
   git clone https://github.com/PW-EITI-STERO-18Z/mobile_STERO-18Z-<nazwisko1>-<nazwisko2> stero_mobile

Wejdź do repozytorium:
   cd stero_mobile

Uruchom skrypt:
Jeśli masz już zainstalowane gazebo w folderze /opt/ws_gazebo
   bash setup_elektron_only_workspace.sh

Jeśli NIE masz jeszcze zainstalowanego gazebo w folderze /opt/ws_gazebo
   bash setup_gazebo_elektron_workspaces.sh

Usuń katalog RCPRG_rosinstall z katalogu stero_mobile:
   rm -r RCPRG_rosinstall

Przejdź do katalogu ~/stero i zbuduj workspace:
   cd ~/stero
   source /opt/ws_elektron/setup.bash
   catkin init
   catkin build
```
### START PROJECT:
```
mkdir -p ws_mobile/src
cd ws_mobile/src
git clone <repozytorium>
cd ..
source /opt/ws_elektron/setup.bash
catkin init
catkin config
catkin build
source devel/setup.bash
roslaunch stero_mobile_init elektron_world.launch
```