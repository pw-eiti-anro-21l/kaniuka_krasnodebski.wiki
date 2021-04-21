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
* pozycję końcówki otrzymujemy poprzez przemnożenie MPJ (u nas n = 3, gdyż taka jest liczba wierszy w tabeli DH 📓 )
![image](https://user-images.githubusercontent.com/80155305/115143976-6821c600-a04a-11eb-81df-f6f0b787c7f4.png)
* wynikowa macierz zawiera wszystkie potrzebne informacje tj. **wektor położenia** oraz **macierz rotacji**
* macierz rotacji przekształcana jest do _kwaternionu_ ponieważ jest to wymagany format w wiadomości _geometry_msgs/Pose.msg_
* pozycję końcówki w formacie _geometry_msgs/PoseStamped_ publikujemy na temacie i wizualizujemy w Rviz2 👓  

### **kdl_dkin.py** 📚 
* węzeł obliczający zadanie kinematyki prostej wykorzystując bibliotekę **KDL**  
* tworzymy obiekt klasy **_Chain()_** i dodajemy do niego kolejne elementy (**_Segments_**)
* _Segment_ definiowany jest przez dwa parametry
1) Rodzaj złącza ( przesuwne/translacyjne oraz względem której osi)
2) Pozycję układu współrzędnych związanego ze złączem ( położenie -> **_Vector()_** oraz orientacja ->**_Rotation.RPY()_** )
* tworzymy w sumie 3 segmenty i kolejno dodajemy je do obiektu klasy _**Chain()**_ ⛓️ 
* parametry potrzebne do określenia zależności pomiędzy kolejnymi układami wczytywane są z pliku _urdf_wartosci.yaml_ będącego wynikiem działania konwertera tablicy DH z poprzedniego zadania laboratoryjnego
* tworzymy listę jako obiekt klasy _**JntArray()**_ - elementy tej listy to zadane położenia złączowe z węzła _/joint_state_publisher_
* program wylicza położenie i pozycje końcówki manipulatora korzystając z **_rekursywnego solvera kinematyki prostej_** 💻 
* podobnie jak w węźle nonkdl_dkin.py przekształcamy orientację do postaci _kwaternionu_ i publikujemy na odpowiednim temacie

### **kartman.rviz** 🔧 
* plik z zapisaną konfiguracją wyświetlania układu związanego z końcówką manipulatora ( nie trzeba już nic ręcznie dodawać w RViz2)

⚠️ W obu wersjach programu dodajemy do końcowego położenia manipulatora _offset_, aby uwzględnić położenie narzędzia w stosunku do ostatniego złącza.

## Instrukcja uruchomienia  🚀 : 
1) Budujemy pakiet komendą: _**colcon build --symlink-install --packages-select lab3_kinematyka_prosta**_
2) Uruchamiamy plik launch : _**ros2 launch lab3_kinematyka_prosta lab3.launch.py**_ ( uruchamiane przez plik launch węzły to _robot_state_publisher_ , _RViz2_, _joint_state_publisher_gui_)
3) W oddzielnych konsolach uruchamiamy węzły obliczające PZK:
- w wersji analitycznej: _**ros2 run lab3_kinematyka_prosta nonkdl**_
- z wykorzystaniem KDL: _**ros2 run lab3_kinematyka_prosta kdl**_
4) W każdej otwartej konsoli przed uruchamianiem węzłów należy wpisać komendę: _**source install/setup.bash**_ ❗ 

## Schemat mechanizmu komunikacji 📞 :  


![image](https://user-images.githubusercontent.com/80155305/115554602-eda5b000-a2ae-11eb-94b3-80414364586f.png)


## Opis przebiegu testów 🧪 :
**Metodologia testów:** Obserwujemy układy związane z końcówką jednocześnie poruszając suwakami w _/joint_states_publisher_gui_.  


### 1. Sprawdzamy zgodność pozycji końcówki manipulatora z poszczególnych węzłów, odczytując pozycje w programie RVIZ2 🧑‍🔬 
<p align="center">
  <img width="460" height="500" src="https://user-images.githubusercontent.com/80155305/115555129-77ee1400-a2af-11eb-81ac-17b1302b090c.png">
</p>

⚠️ **Wyraźnie widać, że pozycja końcówki obliczona przez oba, autorskie węzły jest identyczna. Pozycja układu generowana przez _/tf_ (Transformations) nie jest zgodna z dwoma pozostałymi. Wynika to z faktu, że ten układ związany jest z ostatnim złączem (_link_3__tool_), które jest typu _fixed_. W autorskich węzłach długość końcówki została uwzględniona jako _offset_ - z tego wynika widoczne na powyższej grafice przesunięcie.**

### 2. Wydruki położenia w przestrzenie konfiguracyjnej i operacyjnej z wykorzystaniem programu rqt_plot 📊 :
### Położenie: 
![image](https://user-images.githubusercontent.com/80155305/115555699-17130b80-a2b0-11eb-86f8-12a7c04eda0c.png)  

### Orientacja:  
![image](https://user-images.githubusercontent.com/80155305/115555785-3742ca80-a2b0-11eb-8679-2aafdf51b914.png)


## Obserwacje i wnioski na podstawie przeprowadzonych testów 🤔:
➡️ Orientacja wyliczona przez oba węzły pokrywa się - w tym miejscu należy zauważyć, że orientacja narzędzia(końcówki) jest stała niezależnie od wartości zmiennych złączowych w poszczególnych stawach. Narzędzie zawsze będzie zorientowane poziomo w dodatnim kierunku osi X układu bazowego.  
  
➡️Położenia końcówki wyliczone przez autorskie węzły są zgodne. Na wykresach położenia widać jednak pewne opóźnienie wyznaczania pozycji w węźle wykorzystującym _KDL_. Podejrzewamy, że wynika to najprawdopodobniej z faktu, iż _rekursywny solver kinematyki_ potrzebuje więcej czasu na obliczenia. W stanach ustalonych położenia pokrywają się.




