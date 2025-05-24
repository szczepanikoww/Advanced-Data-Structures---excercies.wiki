Python udostępnia kilka świetnych bibliotek, które umożliwiają generowanie i wyświetlanie grafów w postaci graficznej. W tym poradniku w głównej mierze skupimy się na wytłumaczeniu tego, jak stworzyć i narysować proste grafy za pomocą bibliotek takich jak: ``networkx`` czy ``matplotlib``.

Dokumentacja używanych bibilotek:

1. ``networkx`` - [click here](https://networkx.org/documentation/stable/reference/introduction.html#networkx-basics)
2. ``matplotlib`` - [click here](https://matplotlib.org/stable/index.html)

### 1. Instalacja potrzebnych bibilotek

Najpierw, aby skorzystać z dostępnych biblotek, trzeba najpierw je zainstalować. Możemy to zrobić za pomocą polecenia:

```python
pip install networkx matplotlib
```

* ``networkx`` - biblioteka do tworzenia i analizy struktur grafowych
* ``matplotlob`` - biblioteka do wizualizacji danych 2D

### 2. Tworzenie i rysowanie grafu nieskierowanego

```python
import networkx as nx
import matplotlib.pyplot as plt

# Tworzymy pusty graf nieskierowany
G = nx.Graph()

# Dodajemy krawędzie (wierzchołki są tworzone automatycznie)
G.add_edge("A", "B")
G.add_edge("A", "D")
G.add_edge("B", "D")
G.add_edge("C", "D")
G.add_edge("A", "E")

# Rysujemy graf z etykietami
nx.draw(
    G,
    with_labels=True,
    node_color="#1f78b4",
    node_size=1500,
    font_size=12,
    font_color="white",
    edge_color="gray"
)
plt.title("Graf nieskierowany")
plt.show()
```

![image](https://github.com/user-attachments/assets/516e8db7-a9f0-464c-88f7-38306f89abde)

Funkcja ``nx.Graph()`` tworzy pusty grafy nieskierowany, a funkcja ``add_edge(u,v)`` wywołana na stworzonym wcześniej obiekcie grafu, dodaje krawędź między dwoma wierzchołkami u i v. 


### 3. Tworzenie i rysowanie grafu skierowanego

```python
import networkx as nx
import matplotlib.pyplot as plt

G = nx.DiGraph()  # Graf skierowany

G.add_edge("A", "B")
G.add_edge("B", "A")
G.add_edge("C", "A")
G.add_edge("C", "B")
G.add_edge("D", "C")
G.add_edge("D", "B")

nx.draw(
    G,
    with_labels=True,
    arrows=True,
    node_color="#33a02c",
    node_size=1600,
    font_size=11,
    font_color="white",
    edge_color="black"
)
plt.title("Graf skierowany")
plt.show()
```
![image](https://github.com/user-attachments/assets/28c2d02a-95a7-4f3f-ba22-5317474fcff4)

***

Na potrzeby projektu wystarczą umiejętności rysowania tych dwóch rodzajów grafów. Jeżeli temat cię zaciekawił, zajrzyj do dokumentacji po więcej informacji: [naucz się rysować grafy](https://networkx.org/documentation/stable/reference/drawing.html)

