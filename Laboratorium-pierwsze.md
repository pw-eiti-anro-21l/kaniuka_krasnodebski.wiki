# Cel laboratorium 🤖 :  
Stworzenie programu do sterowania żółwiem. Program powinien zapewnić sterowanie za pomocą innych klawiszy niż oryginalnie w przewodniku, np.: g d p l. Klawisze, którymi się steruje, powinny być wczytywane jako parametry węzłów.

**Wybrany język programowania:**
Python 🐍 

## Opis plików źródłowych 📃 :  
**Nazwa pakietu ROS2:** turtle_keyboard  
**Plik główny programu:** new_keys.py

## new_keys.py ⌨️ 
- korzysta zarówno z bibliotek ROS2 w celu umożliwienia tworzenia węzłów/zadawania prędkości/wczytywania parametrów oraz z bibliotek języka Python - niezbędnych do wczytywania naciśnięć klawiszy sterujących ruchem żółwia 🐢 
- funkcja getKey() odpowiada za obsługę naciśnięcia klawisza sterującego, zwraca wciśnięty na klawiaturze znak w formacie *string*
- ### klasa MyPublisher(Node) 
    - w konstruktorze tworzony jest węzeł my_publisher_node
    - wspomniany węzeł publikuje wiadomość typu Twist na temacie */turtle1/cmd_vel* 
    - wewnątrz klasy zaimplementowano także *timer* zapewniający publikowanie wiadomości co okres *timer_period* ⏲️ 
    - zawiera definicje oraz opisy parametrów (typ *string*):
        - ⬆️ "up" <- klawisz do jazdy na wprost, 
        - ⬇️ "down" <- klawisz do jazdy w tył,
        - ⬅️ "left" <- klawisz do jazdy w lewo,
        - ➡️ "right" <- klawisz do jazdy w prawo,
- metoda turtle_movement()
    - pobiera wartości parametrów z węzła my_publisher_node
    - publikuje wiadomość w formacie Twist() zadając prędkość liniową/kątową w zależności od sterowania

## Plik turtle_keyboard_launch.py
- odpowiada za jednoczesne uruchomienie dwóch węzłów : my_publisher_node oraz turtlesim_node

# Instrukcja uruchomienia 🚀 :
1) zbudowanie pakietu w katalogu roboczym: **colcon build --packages-select turtle_keyboard**
2) w nowym oknie terminala (będąc w katalogu roboczym) należy wskazać źródło plików  **. install/setup.bash**
3) uruchomienie roslaunch **ros2 launch turtle_keyboard turtle_keyboard_launch.py**

Zmiana parametrów możliwa jest na dwa sposoby:
1) Z linii komendy **ros2 param set /my_publisher_node `<parametr>` `<wartość>`**  
 ( Komenda **ros2 param describe /my_publisher_node `<parametr>`** wyświetli opis parametru )  
2) Bezpośrednio w pliku roslaunch  


# Schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji:
Poniżej znajduje się schemat komunikacji **(rqt_graph)**.
Węzeł **my_publisher_node** publikuje informację (wciśnięcia klawiszy) na temacie **/turtle1/cmd_vel**. Węzeł **/turtlesim** subskrybuje ten temat i otrzymuje informacje.  
![](https://scontent-waw1-1.xx.fbcdn.net/v/t1.15752-9/162613069_428657968235856_2666369895475841064_n.png?_nc_cat=100&ccb=1-3&_nc_sid=ae9488&_nc_ohc=gmC3-s9wye8AX9c9ezk&_nc_ht=scontent-waw1-1.xx&oh=e2509814ec428789f6394ed019f9bb03&oe=607AC9AD)  
