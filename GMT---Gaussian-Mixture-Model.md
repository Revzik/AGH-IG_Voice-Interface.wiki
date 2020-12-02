GMM polega na przypasowaniu N krzywych Gaussa do rozkładu danych

![](https://www.researchgate.net/profile/John_Collins9/publication/227298929/figure/fig2/AS:651540402565159@1532350745620/The-Gaussian-mixture-model-for-the-low-market-segment-Data-are-from-26-games-from-finals.png)

Założenia krzywych:
* jest ich N
* każda opisywana przez średnią, wariancję i wagę
* całkowita "wartość modelu" (pole pod wykresem) powinna się sumować do 1

Krzywe te można aproksymować stosując algorytm EM:

E - Expectation
* zaczynamy z losowymi wartościami średnich, wariancji i wagi dla N krzywych
* obliczamy jak dane pasują do modelu

M - Maximisation
* zmieniamy wartości średnich, wariancji i wagi tak, aby pasowały lepiej

Nie zdążyłem zrozumieć za dużo, bo tu troche matmy jest xD
Dość dobrze to jest opisane tutaj: https://stephens999.github.io/fiveMinuteStats/intro_to_em.html

Metoda jest dość mocno matematyczna ale pozwoli fajnie wyrysować przypasowanie modelów (nanieść modele na histogramy parametrów MFCC)