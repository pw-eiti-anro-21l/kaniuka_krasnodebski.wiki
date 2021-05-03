# Interpolacja ruchu 🤖 
## Zakres laboratorium ✏️ : 
- stworzenie węzła ROS interpolującego trajektorię w przestrzeni konfiguracyjnej (w przestrzeni złącz manipulatora)
- przy realizacji zadania należy użyć mechanizmu komunikacji klient - server
- węzeł **jint** (_joints interpolation_) ma przyjmować położenia zadane stawów, czas ruchu oraz inne niezbędne parametry 📔 
- węzeł informuje o zakończeniu interpolacji lub o niemożności jej wykonania ( np. położenia zadane poza wartościami granicznymi lub zerowy czas ruchu ⏲️ )
- węzeł **jint** publikuje kolejne położenia zadane w stawach i przesyła je do węzła _robot_state_publisher_
- wizualizacja poruszającego się robota w programie RViz2 wraz z zaznaczeniem trajektorii końcówki roboczej 🔧 przy użyciu markerów 🖊️ 
### Rodzaje interpolacji 🅰️ ➡️ 🅱️  :
**1)** W wersji podstawowej - interpolacja liniowa 📏  
**2)** W wersji rozszerzonej - interpolacja z ciągłym (np. trapezowym) rozkładem prędkości 🏎️ 

Interpolacja liniowa:
Wzór ogólny dla interpolacji liniowej prezentuje się następująco:  
![image](https://user-images.githubusercontent.com/80155305/116905718-a53baa00-ac3f-11eb-9765-2de2d37bf371.png)  
**Oznaczenia:**  
q(t) - położenie w chwili t  
q0 - położenie początkowe  
qf - położenie końcowe  
tf - czas ruchu/czas zakończenia ruchu ( bo zakładamy, że ruch zaczyna się w chwili t=0) 
W naszym przypadku pozycję zadajemy w sposób dyskretny tzn. co okres próbkowania _**sample_time = 0.1s**_. Co kwant czasu równy 100ms publikujemy wiadomość z kolejnym położeniem stawów robota na topicu _/joint_states_. Całość wykonywana jest w pętli _for_, która wykonywana jest 




## Opis plików źródłowych 📄 : 

## Opis struktury systemu 📞 : 

## Instrukcja uruchomienia systemu 🚀 : 

## Przebieg testów 👨‍🔬 : 






______________________________________________________________________________________

## Druga część zadania -> interpolacja w przestrzeni operacyjnej (Kartezjańskiej) 📐 : 
### Cel zadania ✏️ : 
- generowanie pozycji układu (niezwiązanego z robotem) poprzez interpolację w przestrzeni operacyjnej
- węzeł interpolujący wysyła do RViz2 wiadomośc typu **PoseStamped** z pakietu _geometry_msgs_
- wersja podstawowa - interpolacja położenia ze stałą orientacją 🗺️ 
- wersja rozszerzona - interpolacja również orientacji 🧭 
- wizualizacja poruszającego się układu w RViz2 z zaznaczeniem pozycji 🖊️ 

## Opis plików źródłowych 📄 : 

## Opis struktury systemu 📞 : 

## Instrukcja uruchomienia systemu 🚀 : 

## Przebieg testów 👨‍🔬 : 




