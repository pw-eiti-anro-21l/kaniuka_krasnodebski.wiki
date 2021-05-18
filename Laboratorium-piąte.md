# Kinematyka odwrotna 🤖 

⚠️ Stworzony system opiera się na pakietach ROS2 utworzonych w ramach poprzednich laboratoriów.  


## Zakres laboratorium ✏️ : 
- Tworzymy węzeł _**IKIN**_ rozwiązujący kinematykę odwrotną manipulatora, na którym dotychczas pracowaliśmy.
- Opracowujmy **algorytm analityczny** (bez użycia KDL ❗ ).  
- Przy wyznaczaniu położenia stawów nie uwzględniamy orientacji końcówki - w naszym robocie jest ona stała.
- Węzeł _**IKIN**_ powinien korzystać z parametrów zdefiniowanych w _rosparam_.
- Rozkazy dla węzła _**IKIN**_mają pochodzić z węzła interpolacji trajektorii w przestrzeni operacyjnej.  
- Wyznaczone położenie stawów przesyłamy do robot_state_publisher 🤖  
- Jeżeli wyznaczenie położenia nie jest możliwe, węzeł IKIN nie publikuje nowej pozycji zadanej oraz sygnalizuje błąd w ROS log ⚠️ 
- W wersji rozszerzonej należy uwzględnić ograniczenia kinematyki odwrotnej co do przestrzeni roboczej manipulatora.    
- Porównujemy w RVIZ2, dwie pozycje:  
1) wyznaczoną przez węzeł interpolacji trajektorii w przestrzeni operacyjnej,  
2) pochodzącą z _robot_state_publisher_. 

## Metodologia testowania systemu: 🤔🔬 
- Wysyłamy szereg rozkazów dla węzła interpolacji trajektorii w przestrzeni operacyjnej sprawdzając poprawność wykonania zadania,  
- W szczególności zadajemy z węzła _**ocmd**_ ruch końcówki po prostokącie 🔲 i elipsie ⚪ 
- Ruch ma wykonywać się cyklicznie 🔁 Trajektoria ma pozostawiać ślad w postaci smugi ⚡   
- Ruch powinien wykonywać się poprawnie niezależnie od tego jaka będzie początkowa konfiguracja robota (położenie stawów).  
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


## Trajektoria testowa 📉  : 
Elipsa                     |  Prostokąt
:-------------------------:|:-------------------------:
![](https://user-images.githubusercontent.com/80155305/118735196-331eb400-b840-11eb-9a97-67c28ac627b4.png)  |  ![](https://user-images.githubusercontent.com/80155305/118735138-197d6c80-b840-11eb-8286-9802fe240d0c.png) 
 

 
  
  

## Opis plików źródłowych 📄 :  

## Struktura systemu 📞 :  
![image](https://user-images.githubusercontent.com/80155305/118735257-59445400-b840-11eb-8574-24d7aedb4d2f.png)

## Instrukcja uruchomienia systemu 🚀 :  

## Przebieg testów 👨‍🔬 :  
  
Przebiegi zmiennych z **rqt_plot** potwierdzają zgodność pozycji końcówki robota z poszczególnych potoków przetwarzania pozycji zadanej przez interpolator (z użyciem odwrotnej kinematyki i bez).