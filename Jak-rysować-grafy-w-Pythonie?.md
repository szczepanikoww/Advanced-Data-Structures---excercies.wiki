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
plt.show()  #BEZ plt.show() NASZ GRAF SIĘ NIE WYŚWIETLI
```

![image](https://github.com/user-attachments/assets/516e8db7-a9f0-464c-88f7-38306f89abde)

Funkcja ``nx.Graph()`` tworzy pusty grafy nieskierowany, a funkcja ``add_edge(u,v)`` wywołana na stworzonym wcześniej obiekcie grafu, dodaje krawędź między dwoma wierzchołkami u i v. 


### 3. Tworzenie i rysowanie grafu skierowanego

```python
import networkx as nx
import matplotlib.pyplot as plt

G = nx.DiGraph()  # Graf skierowany

# W tym przypadku kolejność wierzchołków w funkcji add_edge() ma znaczenie 
# - add_edge("A", "B") narysuje krawędź skierowaną od A do B
# - add_edge("B", "A") narysuje krawędź skierowaną od B do A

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
plt.show() #BEZ plt.show() NASZ GRAF SIĘ NIE WYŚWIETLI
```
![image](https://github.com/user-attachments/assets/28c2d02a-95a7-4f3f-ba22-5317474fcff4)

***

## 4. Ustawianie pozycji wierzchołków

Z uwagi na to, że pozycjonowanie wierzchołków przy rysowaniu grafu za pomocą biblioteki ``networkx`` przebiega w sposób losowy (tzn. wierzchołki podczas rysowania są umieszczane w losowych pozycjach), nie zawsze utworzymy ten sam graf na grafice. 

Możemy jednak rozwiązać ten problem w łatwy sposób. Jako argument do funkcji ``networkx.draw()`` możemy przekazać strukturę danych, która będzie zawierała statyczne pozycje dla każdego wierzchołka. Jest to przydatny sposób, ale dla małych grafów. Dla większych grafów ciężko byłoby napisać taką strukturę:

```python
positions = {
    "A": (0, 1),
    "B": (1, 2),
    "C": (2, 1),
    "D": (1, 0),

    "E": (-1, 1),
    "F": (1, 3),
    "G": (3, 1),
    "H": (1, -1),
}

networkx.draw(
    G,          #graf, który chcemy narysować
    positions   #pozycje wierzchołków
    ...
}
```

Aby łatwiej można było sobie wyobrazić, w jaki sposób przypisać pozycje dla każdego wierzchołka wystarczy popatrzyć na obraz poniżej:


![image](https://github.com/user-attachments/assets/29cee394-fb9a-4ec1-aad7-6c59cb37a92e)

Wierzchołki rysowane są w układzie kartezjańskim **(tylko z osiami na odwrót - oś x jest zamieniona z osią y)** i na obrazku powyżej zajmują takie same pozycje, jak w przykładowym kodzie powyżej.
Jeśli chcesz wyświetlić swój graf z siatką, wystarczy, że przed wyświetleniem wykresu dodasz te dwie linijki kodu:

```python
plt.axis('on')
plt.grid(True)
```

Na potrzeby projektu wystarczą umiejętności rysowania tych dwóch rodzajów grafów. Jeżeli temat cię zaciekawił, zajrzyj do dokumentacji po więcej informacji: [naucz się rysować grafy](https://networkx.org/documentation/stable/reference/drawing.html)

