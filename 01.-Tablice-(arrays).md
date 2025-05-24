# Tablice (arrays)
Tablica to najprostsza i jedna z najczęściej używanych struktur danych, która przechowuje elementy w ciągłym bloku pamięci. Każdy element tablicy ma swój indek, co umożliwia szybki i bezpośredni dostęp do danych.

W Pythonie tablica to w rzeczywistości **lista dynamiczna (list)**, która automatycznie zmienia swój rozmiar, ale zachowuje cechy klasycznych tablic:

* szybki dostęp przez indeks: `O(1)`

* liniowe wstawianie i usuwanie (poza końcem): `O(n)`

## Jakie zastosowania mają tablice?
Tablice w Pythonie mają wiele zastosowań, ale to kilka najważniejszych:
* Przechowywanie zbiorów danych (np. listy użytkowników, liczb, słów)
* Wyszukiwanie i sortowanie danych
* Implementacje innych struktur (np. stosu, kolejki)

## Przykładowa implementacja tablic z niektórymi metodami

```python
# Tworzenie tablicy
tablica = [10, 20, 30]

# Dodawanie elementu na końcu
tablica.append(40)  # [10, 20, 30, 40]

# Wstawianie elementu na pozycji 1
tablica.insert(1, 15)  # [10, 15, 20, 30, 40]

# Usuwanie elementu o wartości 20
tablica.remove(20)  # [10, 15, 30, 40]

# Dostęp do elementu
print(tablica[2])  # 30

# Iteracja
for el in tablica:
    print(el)
```
 