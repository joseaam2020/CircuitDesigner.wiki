**Lista enlazada**
Se utilizó una lista enlazada para interactuar con la interfaz en el modo diseño, esta se compone de nodos que se van creando a la hora de hacer divisiones con cables para poner componentes en estas.

**Grafo**
Para poder realizar el circuito los componentes se representarán como vértices de que se comunican mediante las aristas, por lo tanto el uso de la estructura de tipo grafo dirigido lo consideramos como la mejor opción para aplicar para este funcionamiento, además encaja perfectamente ya que el peso de las aristas puede ser utilizado para generar la tensión saliente de la fuente de poder.

**Otras Estructuras**

Para este proyecto se utilizaron varios algoritmos específicos para algunas secciones
como el ordenamiento ascendiente y descendiente de las resistencias presentes en el
circuito, uno de estos fue el “insertion sort”, en el cual según Chhatwani[2] funciona
instertando cada elemento al final de la lista y haciendo varias iteraciones para comparar
cada elemento de la lista para encontrar su posición indicada, consiste en un algoritmo de
ordenamiento que se utiliza para ordenar la lista donde se encuentran las tensiones de las
resistencias en el proyecto, en este algoritmo se toman en subgrupos de orden/desorden y
poco a poco se van haciendo los cambios de posición necesarios hasta llevar la lista al 
4
ordenamiento total. Otro algoritmo utilizado en este proyecto es el “quick sort”, el cual en
[1] CC. A. R. Hoare describe como el uso de particiones de un grupo según un elemento
pivote que divide la lista en sublistas que de manera rápida iría ordenando subgrupo por
subgrupo hasta unir todas las sublistas en la lista principal donde devolvería el conjunto ya
ordenado de la manera que se requiera.
El uso del algoritmo de Dijkstra descrito por Y.-zhou Chen, S.-fei Shen, T. Chen, etc. [3]
como ciclos a través de un grupo de elementos en el cual todos empiezan como valores
provisionales y posteriormente se convierten en valores permanentes al hacer
comparaciones. Este es utilizado para encontrar por medio de recorrer el grafo la arista que
contiene el menor valor en peso de todas las aristas en el grafo, esto sería utilizado para
definir cuál es el camino con menor tensión en el circuito.

[1] CC. A. R. Hoare, “Quicksort,” The Computer Journal, vol. 5, no. 1, pp. 10–16, Jan.
1962.

[2] Chhatwani, P., Insertion Sort with its Enhancement. International Journal of
Computer Science and Mobile Computing, vol. 3, no. 3) pp.801-806. 2014.
12

[3] Y.-zhou Chen, S.-fei Shen, T. Chen, and R. Yang, “Path Optimizing Study for Vehicles
Evacuation Based on Dijkstra algorithm,” Procedia Engineering, pp. 159–165, 2014.