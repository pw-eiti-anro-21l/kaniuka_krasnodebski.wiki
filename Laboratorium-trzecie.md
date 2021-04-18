# Kinematyka prosta 🤖 
## Zakres laboratorium ✏️ :
* stworzenie węzła **NONKDL_DKIN**, który będzie rozwiązywał prostą kinematykę manipulatora metodą analityczną bez użycia KDL   
* stworzenie drugiego, analogicznego węzła **KDL_DKIN** z użyciem KDL (Kinematics and Dynamics Library) 
* porównanie działania dwóch autorskich węzłów **NONKDL_DKIN** i **KDL_DKIN** w programie RViz2  

⚠️ Węzły otrzymują położenie zadane stawów z węzła _joint_state_publisher_, rezultat (pozycja końcówki _geometry_msgs/PoseStamped_) jest publikowany na temacie i wizualizowany w RVIZ). Nie interpolujemy ruchu.

## Opis plików źródłowych 📁 :  
### **nonkdl_dkin.py**  📈 
* węzeł obliczający zadanie kinematyki prostej na podstawie operacji na macierzach przekształcenia jednorodnego (MPJ)
* subskrybuje temat _/joint_state_publisher_ (konkretnie Joint State Publisher GUI) z którego otrzymuje położenia zadane w poszczególnych złączach
* parametry potrzebne do utworzenia MPJ wczytywane są z pliku _Tablica_MD-H.json_
* macierz opisująca wzajemne położenie dwóch układów współrzędnych tworzona jest zgodnie ze wzorem:  
![image](https://user-images.githubusercontent.com/80155305/115143932-33157380-a04a-11eb-9c71-4a92f4794da2.png)
* pozycję końcówki otrzymujemy poprzez przemnożenie MPJ (w naszym przypadku n = 3, gdyż tak jest liczba wierszy w tabeli DH 📓 )
![image](https://user-images.githubusercontent.com/80155305/115143976-6821c600-a04a-11eb-81df-f6f0b787c7f4.png)
* wynikowa macierz zawiera wszystkie potrzebne informacje tj. **wektor położenia** oraz **macierz rotacji**
* macierz rotacji przekształcana jest do _kwaternionu_ ponieważ jest to wymagany format w wiadomości _geometry_msgs/Pose.msg_
* pozycję końcówki w formacie _geometry_msgs/PoseStamped_ publikujemy na temacie i wizualizujemy w Rviz2 👓  

### **kdl_dkin.py** 📚 
* węzeł obliczający zadanie kinematyki prostej na wykorzystując bibliotekę **KDL**  
* tworzymy obiekt klasy **_Chain()_** i dodajemy do niego kolejne elementy (**_Segments_**)
* _Segment_ definiowany jest przez dwa parametry
1) Rodzaj złącza ( przesuwne/translacyjne oraz względem której osi)
2) Pozycję układu współrzędnych związanego ze złączem ( położenie -> **_Vector()_** oraz orientacja ->**_Rotation.RPY()_** )
* tworzymy w sumie 3 segmenty i kolejno dodajemy je do obiektu klasy _**Chain()**_ ⛓️ 
* parametry potrzebne do określenia zależności pomiędzy kolejnymi układami wczytywane są z pliku _urdf_wartosci.yaml_ będącego wynikiem działania konwertera tablicy DH z poprzedniego zadania laboratoryjnego
* tworzymy listę jako obiekt klasy _**JntArray()**_ - elementy tej listy to zadane położenia złączowe z węzła _/joint_state_publisher_
* program wylicza położenie i pozycje końcówki manipulatora korzystając z rekursywnego solvera kinematyki prostej 💻 
* podobnie jak w węźle nonkdl_dkin.py przekształcamy orientacje do postaci _kwaternionu_ i publikujemy na odpowiednim temacie

### **kartman.rviz** 🔧 
* plik z zapisaną konfiguracją wyświetlania układu związanego z końcówką manipulatora ( nie trzeba już nic ręcznie dodawać w RViz2)

⚠️ W obu wersjach programu dodajemy do końcowego położenia manipulatora _offset_, aby uwzględnić położenie narzędzia w stosunku do ostatniego złącza.

## Instrukcja uruchomienia  🚀 : 
1) Budujemy pakiet komendą: _**colcon build --symlink-install --packages-select lab3_kinematyka_prosta**_
2) Uruchamiamy plik launch : _**ros2 launch lab3_kinematyka_prosta lab3.launch.py**_ ( uruchamiane przez plik launch węzły to _robot_state_publisher_ , _RViz2_, _joint_state_publisher_gui_)
3) W oddzielnych konsolach uruchamiamy węzły obliczające PZK:
- w wersji analitycznej: _**ros2 run lab3_kinematyka_prosta nonkdl**_
- z wykorzystaniem KDL: _**ros2 run lab3_kinematyka_prosta kdl**_
4) ❗ W każdej otwartej konsoli przed uruchamianiem węzłów należy wpisać komendę: _**source install/setup.bash**_ ❗ 

## Schemat mechanizmu komunikacji 📞 :

[ screen z rqt node graph]


## Opis przebiegu testów 🧪 :

### 1. Sprawdzamy zgodność pozycji końcówki manipulatora z poszczególnych węzłów, odczytując pozycje w programie RVIZ2 🧑‍🔬 

[ screen ze zbliżeniem na końcówkę manipulatora]

### 2. Wydrukami położenia w przestrzenie konfiguracyjnej i operacyjnej z wykorzystaniem programu rqt_plot 📊 :

[ 6 screenów z rqt_plot]

## Obserwacje i wnioski na podstawie przeprowadzonych testów 🤔:
[ najpierw zróbmy testy -> potem będą wnioski :-) ]




