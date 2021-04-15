# Modelowanie i wizualizacja manipulatora 🤖 
## Zakres laboratorium: ✏️ 
* stworzenie programu przeliczającego parametry Denavita-Hartenberga na reprezentacje rotacji adekwatną dla URDF (RPY lub kwaternion)
* stworzenie pliku URDF o zadanych parametrach w notacji DH w dwóch wersjach: z zablokowanymi oraz z ruchomymi stawami
* wizualizacja obydwu wersji w programie RViz2
## Tablica parametrów DH 📄 
Nasz manipulator opisywany jest zgodnie z notacją DH przez 4 parametry. Tabela DH prezentuje się następująco:
(dla ustalenia uwagi przyjęto, że układ zerowy ma oś z położoną w płaszczyźnie poziomej i oś x skierowaną w dół)  
![image](https://user-images.githubusercontent.com/80155305/113685976-13d02b00-96c7-11eb-81cd-5808708e7046.png)


Po naszkicowaniu robota i odpowiednim zorientowaniu poszczególnych układów współrzędnych okazało się, że jest to manipulator kartezjański. Wstępnie utworzony plik URDF pozwolił na wizualizację robota:  
### 1) Widok struktury manipulatora z programu RViz2  
![image](https://user-images.githubusercontent.com/80155305/113690677-f5206300-96cb-11eb-9403-c276c9f7fe4f.png)  
### 2) Układy współrzędnych związane z kolejnymi złączami manipulatora  
![image](https://user-images.githubusercontent.com/80155305/113692807-37e33a80-96ce-11eb-85de-cd20648cfdfc.png)

W celu uproszczenia opisu pracy nad tym robotem postanowiliśmy go nazwać 😃 . Manipulator kartezjański w języku angielskim to _**cart**esian **man**ipulator_ - nadaliśmy mu lekko spolszczoną nazwę **KARTMAN**.

### Konwerter DH <-> RPY :left_right_arrow: :
Opis plików:
* **convert_dh.py** - program wczytuję tablicę DH z pliku w formacie .json, następnie tworzy stosowne macierze przekształcenia jednorodnego. Na podstawie macierzy wynikowej powstałej z wymnożenia czterech macierzy (_Trans_z , Rot_z, Trans_x, Rot_x_) wylicza zestaw kątów _RPY_ oraz wzajemnych położeń złącz. Program korzysta z dedykowanej biblioteki _PyKDL_ (Kinematics and Dynamics Library)
* **Tablica_MD-H.json** - plik z tabelą DH w formacie .json
* **urdf_wartosci.yaml** - plik zwracany przez _convert_dh.py_ z wyliczonymi położeniami i orientacjami układów współrzędnych związanych ze złączami manipulatora

### URDF :computer::
Plik **kartman.urdf.xacro.xml** zawiera opis manipulatora w URDF. Robota umieszczamy na podstawie, która unosi go ponad poziom ziemi. Do ostatniego członu dołączamy narzędzie 🔨(tool) bez wewnętrznych stopni swobody. Parametry (między innymi długości członów) wczytujemy z serwera parametrów poprzez dodanie wskazania na plik **urdf_wartosci.yaml** na początku opisu robota w pliku **kartman.urdf.xacro.xml**.

### Stawy zablokowane :no_entry::
W pierwszym podejściu ustawiamy typ wszystkich stawów manipulatora na "fixed". Następnie tworzymy plik launch, który uruchamia węzeł _robot_state_publisher_ oraz wizualizator _RViz2_.  
### Schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji:  
Węzeł _robot state publisher_ publikuje na temacie _tf_ informację o stanie robota (położeniach i orientacjach jego poszczególnych elementów). Po uruchomieniu wizualizacji w RViz2 mamy możliwość wyboru tematu - temat _/robot_description_ pośredniczy w nawiązaniu połączenia z wizualizatorem i dzięki temu możemy zobaczyć strukturę manipulatora oraz ułożenie układów współrzędnych związanych ze stawami (_tf_).

   
![image](https://user-images.githubusercontent.com/80155305/113694871-90b3d280-96d0-11eb-8ad9-9b740bd50fa7.png)

### Stawy ruchome :heavy_check_mark::
Plik **kartman_move.urdf.xacro.xml** opisuje robota z ruchomymi połączeniami między członami. Ponieważ Kartman ma przeguby przesuwne (translacyjne), pierwsze trzy złącza są typu _"prismatic"_, a złącze ostatnie pozostaje nieruchome (_"fixed"_), gdyż narzędzie nie ma wewnętrznych stopni swobody.  
### Struktura mechanizmu komunikacji:

![image](https://user-images.githubusercontent.com/80155305/114059691-eafd9080-9894-11eb-8561-b8592b75f71c.png)


W tym wypadku tworzymy dwa pliki _launch_. Pierwszy uruchamia RViz2 oraz węzeł __robot_state_publisher__, a drugi - węzeł __joint_state_publisher_gui__. _Joint_state_publisher_gui_ generuje wartości złączowe (w naszym przypadku przesunięcia) i publikuje je na temacie _/joint_states_. Uściślając, _joint_state_publisher_gui_ jest narzędziem do "debuggowania" struktury robota na etapie, gdy nie posiadamy jeszcze np. programu do sterowania położeniem manipulatora (będzie to temat kolejnego zadania). GUI pozwala nam na ustawianie wartości złączowych przy pomocy suwaków, dzięki czemu możemy sprawdzić np. poprawność limitów przesunięć w złączach.  

## Uruchomienie 🚀 :
1. Przed uruchomieniem należy zainstalować niezbędne pakiety (komendy poniżej):  
**sudo apt install ros-foxy-xacro**  
**sudo apt install ros-foxy-joint-state-publisher**  
**sudo apt install ros-foxy-joint-state-publisher-gui**  
2. W przestrzeni roboczej budujemy pakiet komendą: **colcon build --symlink-install --packages-select lab2_manipulator**
3. Wskazujemy w konsoli na pliki żródłowe: **source install/setup.bash**
4. [Zblokowane stawy]  
* Uruchamiamy plik launch: **ros2 launch lab2_manipulator demo.launch.py**
5. [Ruchome stawy] 
* W pierwszej konsoli : **ros2 launch lab2_manipulator demo2.launch.py** 
*  w drugiej konsoli **ros2 launch lab2_manipulator demo3.launch.py** (w drugiej konsoli również należy wskazać ścieżkę do plików źródłowych)

## Wyniki testów 📊 :
### Testy sprawdzające poprawność działania systemu przeprowadziliśmy wykorzystując narzędzie _**rqt_plot**_:  
![image](https://user-images.githubusercontent.com/80155305/114950818-2af3e300-9e54-11eb-8474-8381d2efca63.png)  
![image](https://user-images.githubusercontent.com/80155305/114950911-51b21980-9e54-11eb-82a2-b6ec422b9b8d.png)
