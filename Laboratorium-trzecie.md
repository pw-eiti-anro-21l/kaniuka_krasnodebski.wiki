# Kinematyka prosta 🤖 
## Zakres laboratorium ✏️ :
* stworzenie węzła NONKDL_DKIN, który będzie rozwiązywał prostą kinematykę manipulatora metodą analityczną bez użycia KDL  
(Węzeł otrzymuje położenie zadane stawów z węzła joint_state_publisher, rezultat (pozycja końcówki geometry_msgs/PoseStamped) ma być publikowany na temacie i wizualizowany w RVIZ)  
* stworzenie drugiego, analogicznego węzła KDL_DKIN z użyciem KDL  
* porównanie działania dwóch autorskich węzłów NONKDL_DKIN i KDL_DKIN w programiw RViz2