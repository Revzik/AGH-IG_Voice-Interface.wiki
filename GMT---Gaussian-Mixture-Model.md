 ### Co to?

Gaussian mixture models are a probabilistic model for representing normally distributed subpopulations within an overall population. Mixture models, in general, don't require knowing which subpopulation a data point belongs to, allowing the model to learn the subpopulations automatically. Since subpopulation assignment is not known, this constitutes a form of unsupervised learning.

***
### Cel

Dla mapowania charakterystyk mówców, czyli znajdowania
funkcji zależności między cechami mówcy źródłowego i
docelowego, większość systemów konwersji korzysta z trzech
podstawowych narzędzi: 
* kwantyzacji wektorowej VQ (ang. Vector
Quantization), 
* liniowej kombinacji rozkładów normalnych GMM
(ang. Gaussian Mixture Model)
* sztucznych sieci neuronowych
ANN (ang. Artificial Neural Networks). 

GMMs have been used for feature extraction from speech data
***
### Algorytm EM:

1. Podziel histogram na części - każda część odpowiada współczynnikowi Gaussa reprezentującego daną cechę (części są chyba tylko 2)
1. Wyliczamy średnią i wariancję dla każdego współczynnika i przydzielami im wagę (dla 2 - 0,5)
1. Wyliczamy nowe średnie, wariancje i wagi dla każdego komponentu według wzorów
1. Powtarzamy krok 3 póki parametry nie zbliżą się do początkowych 

<a href="https://ibb.co/vQWMsq8"><img src="https://i.ibb.co/1dN4sQx/Przechwytywanie.png" alt="Przechwytywanie" border="0"></a>
***

### Przydatne Źródła
* [Film na Youtubie - bardzo proste wyjaśnienie](https://www.youtube.com/watch?v=fVsmnZqrBUs&ab_channel=ADipLearn)
* [Film na Youtubie - GMM clustering](https://www.youtube.com/watch?v=DODphRRL79c&ab_channel=MachineLearningTV)
* [Film na Youtube - podstawy](https://www.youtube.com/watch?v=Rkl30Fr2S38&ab_channel=mathematicalmonk)
* [Film na Youtube - bardziej algorytmiczne'/matematyczne podejście, wzory](https://www.youtube.com/watch?v=qMTuMa86NzU&ab_channel=AlexanderIhler)
* [Przykład Python](https://jakevdp.github.io/PythonDataScienceHandbook/05.12-gaussian-mixtures.html)
* [Wykład ze Stanfordu o GMM](http://statweb.stanford.edu/~tibs/stat315a/LECTURES/em.pdf)
* [Zbiór artykułów o GMM](https://www.sciencedirect.com/topics/engineering/gaussian-mixture-model)

