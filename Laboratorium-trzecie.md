# Kinematyka prosta 🤖 
## Zakres laboratorium ✏️ :
* stworzenie węzła **NONKDL_DKIN**, który będzie rozwiązywał prostą kinematykę manipulatora metodą analityczną bez użycia KDL   
* stworzenie drugiego, analogicznego węzła **KDL_DKIN** z użyciem KDL (Kinematics and Dynamics Library) 
* porównanie działania dwóch autorskich węzłów **NONKDL_DKIN** i **KDL_DKIN** w programie RViz2  

⚠️ Węzły otrzymują położenie zadane stawów z węzła _joint_state_publisher_, rezultat (pozycja końcówki _geometry_msgs/PoseStamped_) ma być publikowany na temacie i wizualizowany w RVIZ) 

## Opis plików źródłowych 📁 :

## Instrukcja uruchomienia  🚀 : 

* nonkdl_dkin.py - 


* węzeł obliczający zadanie kinematyki prostej na podstawie operacji na macierzach przekształcenia jednorodnego (MPJ)
* subskrybuje temat _/joint_state_publisher_ (konkretnie Joint State Publisher GUI) z którego otrzymuje położenia zadane w poszczególnych złączach
* parametry potrzebne do utworzenia MPJ wczytywane są z pliku _Tablica_MD-H.json_
* macierz opisująca wzajemne położenie dwóch układów współrzędnych tworzona jest zgodnie ze wzorem:  
![image](https://user-images.githubusercontent.com/80155305/115143932-33157380-a04a-11eb-9c71-4a92f4794da2.png)
* pozycję końcówki otrzymujemy poprzez przemnożenie MPJ (w naszym przypadku n = 3 -> liczba wierszy w tabeli DH 📓 ):
![image](https://user-images.githubusercontent.com/80155305/115143976-6821c600-a04a-11eb-81df-f6f0b787c7f4.png)
* wynikowa macierz zawiera wszystkie potrzebne informacje tj. wektor położenia oraz macierz rotacji
* macierz rotacji przekształcana jest do kwaternionu ponieważ jest to wymagany format w wiadomości _geometry_msgs/Pose.msg_
* pozycję końcówki w formacie _geometry_msgs/PoseStamped_ publikujemy na temacie i wizualizujemy w Rviz2 👓  




* kdl_dkin.py - 
* węzeł obliczający zadanie kinematyki prostej na wykorzystując bibliotekę KDL  
* tworzymy obiekt klasy _Chain()_ i dodajemy do niego kolejne elementy (_segments_)
* _segment_ definiowany jest przez dwa parametry
1) Rodzaj złącza ( przesuwne/translacyjne oraz względem której osi)
2) Pozycja układu współrzędnych związanego ze złączem ( położenie - Vector() oraz orientacja - RPY() )
* tworzymy w sumie 3 segmenty i kolejno dodajemy je do obiektu klasy Chain() ⛓️ 
* parametry potrzebne do określenia zależności pomiędzy kolejnymi układami wczytywane są z pliku _urdf_wartosci.yaml_ będącego rezultatem działania konwertera tablicy DH z poprzedniego zadania laboratoryjnego
* tworzymy listę jako obiekt klasy JntArray() - elementy tej listy to zadane położenia złączowe z węzła _/joint_state_publisher_
* program wylicza położenie i pozycje końcówki manipulatora korzystając z rekursywnego solvera kinematyki prostej
* podobnie jak w węźle nonkdl_dkin.py przekształcamy orientacje do postaci kwaternion i publikujemy na odpowiednim temacie

⚠️  




## Opis przebiegu testów 🧪 :

### 1. Sprawdzamy zgodność pozycji końcówki manipulatora z poszczególnych węzłów, odczytując pozycje w programie RVIZ2 🧑‍🔬 

[ screen ze zbliżeniem na końcówkę manipulatora]

### 2. Wydrukami położenia w przestrzenie konfiguracyjnej i operacyjnej z wykorzystaniem programu rqt_plot 📊 :

[ 6 screenów z rqt_plot]

