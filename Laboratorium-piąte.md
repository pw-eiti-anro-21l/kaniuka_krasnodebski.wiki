# Kinematyka odwrotna 🤖 

⚠️ Stworzony system opiera się na pakietach ROS2 utworzonych w ramach poprzednich laboratoriów.  


## Zakres laboratorium ✏️ : 
- Tworzymy węzeł _**IKIN**_ rozwiązujący kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy.
- Opracowujmy **algorytm analityczny** (bez użycia KDL ❗).  
- Przy wyznaczaniu położenia stawów nie uwzględniamy orientacji końcówki - w naszym robocie jest ona stała.
- Węzeł _**IKIN**_ powinien korzystać z parametrów zdefiniowanych w _rosparam_.
- Rozkazy dla węzła _**IKIN**_ mają pochodzić z węzła interpolacji trajektorii w przestrzeni operacyjnej.  
- Wyznaczone położenie stawów przesyłamy do _robot_state_publisher_ 🤖  
- Jeżeli wyznaczenie położenia nie jest możliwe, węzeł IKIN nie publikuje nowej pozycji zadanej oraz sygnalizuje błąd w **ROS Log** ⚠️ 
![image](https://user-images.githubusercontent.com/80155305/118735372-9872a500-b840-11eb-8d84-73988cb102f7.png)
- W wersji rozszerzonej należy uwzględnić ograniczenia kinematyki odwrotnej co do przestrzeni roboczej manipulatora.    
- Porównujemy w RVIZ2, dwie pozycje 👓:  
1) wyznaczoną przez węzeł interpolacji trajektorii w przestrzeni operacyjnej,  
2) pochodzącą z _robot_state_publisher_. 

## Metodologia testowania systemu: 🤔🔬 
- Wysyłamy szereg rozkazów dla węzła interpolacji trajektorii w przestrzeni operacyjnej sprawdzając poprawność wykonania zadania,  
- W szczególności zadajemy z węzła _**ocmd**_ ruch końcówki po prostokącie 🔲 i elipsie ⚪ 
- Ruch ma wykonywać się cyklicznie 🔁 Trajektoria ma pozostawiać ślad w postaci smugi ⚡   
- Ruch powinien wykonywać się poprawnie niezależnie od tego, jaka będzie początkowa konfiguracja robota (położenie stawów).  
- Początkową konfigurację można zadawać korzystając ze struktury systemu z poprzedniego zadania (interpolacji w przestrzeni złącz).  

## Algorytm analityczny 🎰 :  
Nasz manipulator opisywany jest zgodnie z notacją DH przez 4 parametry. Tabela DH prezentuje się następująco:
(dla ustalenia uwagi przyjęto, że układ zerowy ma oś z położoną w płaszczyźnie poziomej i oś x skierowaną w dół)  
![image](https://user-images.githubusercontent.com/80155305/113685976-13d02b00-96c7-11eb-81cd-5808708e7046.png)  
* macierz opisująca wzajemne położenie dwóch układów współrzędnych tworzona jest zgodnie ze wzorem:  
![image](https://user-images.githubusercontent.com/80155305/115143932-33157380-a04a-11eb-9c71-4a92f4794da2.png)
* pozycję końcówki otrzymujemy poprzez przemnożenie MPJ (u nas n = 3, gdyż taka jest liczba wierszy w tabeli DH 📓 )
![image](https://user-images.githubusercontent.com/80155305/115143976-6821c600-a04a-11eb-81df-f6f0b787c7f4.png)
* wynikowa macierz zawiera wszystkie potrzebne informacje tj. **wektor położenia** oraz **macierz rotacji**  
![image](https://user-images.githubusercontent.com/80155305/118736604-467f4e80-b843-11eb-88e8-453632ff1867.png)


## Trajektoria testowa 📉  : 
Elipsa                     |  Prostokąt
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/80155305/118735196-331eb400-b840-11eb-9a97-67c28ac627b4.png)  |  ![](https://user-images.githubusercontent.com/80155305/118735138-197d6c80-b840-11eb-8286-9802fe240d0c.png) 
### Legenda:  
⚪ - trajektoria testowa wyznaczana przez _**oint_control_srv**_  
 

 
  
  

## Opis plików źródłowych 📄 : 
_**ikin.py**_ - w pliku zaimplementowaliśmy algorytm obliczający wartości zmiennych złączowych dla zadanego położenia końcówki manipulatora (odwrotne zadanie kinematyki). Parametry takie jak długości członów wczytywane są z serwera parametrów 💻. W przypadku gdy zmienna złączowa wychodzi poza dozwolony limit generowany jest błąd w ROS Log ⚠️. Końcówka manipulatora podczas przemieszczania pozostawia ślad swojej trajektorii w postaci smugi 🖍️ (obsługa przy pomocy _Marker Arrays_). 
   
**_oint.py_** - plik zawiera węzeł klienta serwisu 📞 odpowiedzialnego za generowanie trajektorii testowej 〽️. Sprawdza poprawność parametrów wywołania serwisu. Wspomniane parametry to kolejno:  
- _czas_ zakreślenia pełnej trajektorii testowej ⌚ 
- _kształt_ trajektorii testowej ➡️  **prostokąt** lub **elipsa**
- _parametr **a** figury_  - długość pierwszego boku prostokąta lub półoś wielka elipsy
- _parametr **b** figury_  - długość drugiego boku prostokąta lub półoś mała elipsy  
  
✅ Po pozytywnym zakończeniu wykreślania trajektorii serwis zwraca wiadomość z parametrami trajektorii oraz z potwierdzeniem wykonania zlecenia.
  
**_oint_control_srv.py_** - plik z węzłem serwisu generującego trajektorię testową. Wyróżniamy dwa typy interpolacji:
* **rectangle** - prostokątna  
* **ellipse** - eliptyczna  
  
Serwis wykorzystuje wartości długości członów manipulatora wczytywane z pliku _.json_. Kolejne punkty obu figur zadawane są z krokiem dyskretnym. Gęstość punktów na obwodzie figury zależy od ilorazu zadanego czasu generacji trajektorii przez czasu próbkowania (100 ms).


## Uwzględnienie ograniczeń manipulatora podczas śledzenia trajektorii 🛑 : 
Elipsa                     |  Prostokąt
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/80155305/118841702-d1565c80-b8c8-11eb-8429-16c23daced30.png)  |  ![](https://user-images.githubusercontent.com/80155305/118841408-95bb9280-b8c8-11eb-87b6-2510c17b693e.png) 
### Legenda:  
🔴 - część trajektorii testowej poza zasięgiem manipulatora  
🟢 - część trajektorii testowej przebyta przez końcówkę manipulatora (będąca w jego zasięgu)



## Struktura systemu 📞 :  
![image](https://user-images.githubusercontent.com/80155305/118735257-59445400-b840-11eb-8574-24d7aedb4d2f.png)
 
## Instrukcja uruchomienia systemu 🚀 : 
1) Zbudowanie paczki z definicjami struktur komunikacji  
**colcon build --symlink-install --packages-select interpolation_interfaces**  
2) Zbudowanie właściwego pakietu dla zadania piątego  
**colcon build --symlink-install --packages-select lab5_kinematyka_odwrotna**  
3) Uruchomienie Rviz2 wraz z konfiguracją  
**ros2 launch lab5_kinematyka_odwrotna lab3.launch.py**  
4) Uruchomienie serwisu  
**ros2 run lab5_kinematyka_odwrotna service2**  
5) Podanie parametrów przy uruchamianiu węzła klienta serwisu  
**ros2 run lab5_kinematyka_odwrotna client2 [ _`czas`_ _`rodzaj_trajektorii_testowej`_ _`parametr_a_figury`_ _`parametr_b_figury`_]**  
6) Uruchomienie właściwego węzła IKIN  
**ros2 run lab5_kinematyka_odwrotna ikin**
7) Uruchomienie węzła zaznaczającego pozycję narzędzia (do celów testowo - porównawczych)  
**ros2 run lab5_kinematyka_odwrotna kdl**  
  
**EWENTUALNIE ⬇️** - zadanie początkowej pozycji startowej innej niż domyślna po odpaleniu RViz2  
8) Uruchomienie serwisu interpolacji trajektorii  
**ros2 run lab5_kinematyka_odwrotna service**  
9) Podanie parametrów przy uruchamianiu węzła klienta serwisu interpolacji trajektorii  
**ros2 run lab5_kinematyka_odwrotna client [_`przesunięcie w złączu #1`_ _`przesunięcie w złączu #2`_ _`przesunięcie w złączu #3`_ _`czas`_ _`typ`_]**  

⚠️ Przy uruchamianiu kolejnych węzłów w nowych oknach konsoli należy wskazać na pliki źródłowe ROS2: **source install/setup.bash** ❗ 

## Przebieg testów 👨‍🔬 :  

## Porównanie trajektorii testowej oraz trajektorii końcówki manipulatora 🕵️ : 
Elipsa                     |  Prostokąt
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/80155305/118870251-9e22c600-b8e6-11eb-995c-62b33eb5af8e.png)  |  ![](https://user-images.githubusercontent.com/80155305/118870314-b1ce2c80-b8e6-11eb-8a20-7a9f2812dcc2.png) 
### Legenda:  
⚪ - trajektoria testowa wyznaczana przez _**oint_control_srv**_   
🟢 - część trajektorii testowej przebyta przez końcówkę manipulatora 

## Wykresy rqt_graph 📊: 
![image](https://user-images.githubusercontent.com/80155305/118879985-a03e5200-b8f1-11eb-8ced-1c278d0c244c.png)  
![image](https://user-images.githubusercontent.com/80155305/118882310-599e2700-b8f4-11eb-807b-8ad269924148.png)
Przebiegi zmiennych z **rqt_plot** potwierdzają zgodność pozycji końcówki robota z poszczególnych potoków przetwarzania pozycji zadanej przez interpolator (z użyciem odwrotnej kinematyki i bez). Na wykresie nie zamieszczono przebiegów dla współrzędnej **x**, ponieważ końcówka robota śledzi trajektorię poruszając się jedynie w płaszczyźnie _**YZ**_.