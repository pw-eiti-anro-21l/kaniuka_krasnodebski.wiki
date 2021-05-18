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

## Algorytm analityczny 🎰 

 
  
  

## Opis plików źródłowych 📄 :  

## Struktura systemu 📞 :  

## Instrukcja uruchomienia systemu 🚀 :  

## Przebieg testów 👨‍🔬 :  
  
Przebiegi zmiennych z **rqt_plot** potwierdzają zgodność pozycji końcówki robota z poszczególnych potoków przetwarzania pozycji zadanej przez interpolator (z użyciem odwrotnej kinematyki i bez).