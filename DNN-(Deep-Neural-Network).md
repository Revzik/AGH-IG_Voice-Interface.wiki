Wbrew pozorom sieć jest chyba najprostsza w działaniu

https://www.youtube.com/watch?v=aircAruvnKk

![](https://www.kdnuggets.com/wp-content/uploads/deep-neural-network.jpg)

Modelujemy sobie strukturę na wzór tej na obrazku. 
Struktura składa się z danej ilości warstw, w których są dane ilości neuronów.
Pierwsza warstwa ma tyle neuronów (wejściowych) ile mamy parametrów (chyba xd)
Ostatnia warstwa ma tyle neuronów ile mamy klas (ilości słów w słowniku)

Struktura:
* Każdy neuron z warstwy n połączony jest z każdym neuronem warstwy n + 1
* Każde połączenie ma swoją wagę
* Każdy neuron warstwy ukrytej ma swój dodatkowy "bias" czyli stałą wartość, która dodawana jest do "sygnału" wejściowego
* Każdy neuron może być aktywowany, o czym decyduje ilość "sygnału" wejściowego oraz funkcja aktywacji (np. ReLU)

Zasada działania:
* Na podstawie danych wejściowych (naszych współczynników MFCC dla danego słowa albo ich rozkładu - trzeba doczytać) przesyłane są dane do 2 warstwy
* Neurony na podstawie danych i wag w kanałach wejściowych oraz "biasu" obliczają sobie wartości
* Wartości te są przepuszczane przez funkcję aktywacji, która (najczęściej) normalizuje wartość do zakresu 0-1 i ostatecznie decyduje czy neuron zostanie aktywowany
* Kombinacja aktywowanych neuronów aktywuje kolejne aż do ostatniej warstwy
* W ostatniej warstwie sieć decyduje o przypisaniu danej klasy do danych

Uczenie polega na znajdowaniu minimów dla kolejnych wartości