### W skrócie: 

VAD to algorytmy które mają na celu rozróżnienie ciszy od mowy i wycięcie odpowiednich fragmentów mowy w sygnale.

### Na jakiej podstawie działają?
The different measures which are used in VAD methods include spectral slope, correlation coefficients, log likelihood ratio, cepstral, weighted cepstral, and modified distance measures.

***

[Bardzo fajna książka po angielsku](https://books.google.pl/books?hl=pl&lr=&id=OuSgDwAAQBAJ&oi=fnd&pg=PA1&dq=voice+activity+detection&ots=H1zbbFEf1r&sig=TxczVScRcjbuEjPKxT-N4hY29tY&redir_esc=y#v=onepage&q=voice%20activity%20detection&f=false)


***

[Artykuł po polsku, porównane wyniki otrzymane dla paru metod](https://fc.put.poznan.pl/sites/default/files/Weychan_streszczenie.pdf)
### Gość porównuje 4 algorytmy VAD:
- oparty na energii sygnału, 
- algorytm Jang’a oparty na amplitudzie sygnału, 
- algorytm wykorzystujący różnice wyższych rzędów (Jang HOD, high-order differences)
- algorytm bazujący na szybkości zmian znaku w reprezentacji cyfrowej sygnału 


***
[Książka po polsku, przegląd algorytmów VAD od strony 34 :D](https://pbc.gda.pl/Content/29870/kupryjanow_adam_phd.pdf)
 ### Zakłada się, iż idealny VAD powinien cechować się następującymi własnościami:
1. odpornością na szum – niezależnie od SNR oraz charakteru sygnału
zakłócającego, algorytm powinien osiągać wysoki współczynnik poprawnie
rozpoznany ramek sygnału mowy oraz ramek szumowych.
1. dokładnością – zarówno w detekcji wystąpień mowy jak i w detekcji
fragmentów szumowych,
1. adaptacyjnością do różnych warunków pracy – algorytm powinien być w stanie
dopasowywać się do różnej charakterystyki widmowej i poziomu szumu,
1. prostotą – zbyt duża złożoność obliczeniowa może wprowadzać ograniczenia
związane z możliwością wykorzystania algorytmu do detekcji mowy w czasie
rzeczywistym,
1. pracą w czasie rzeczywistym – w większości zastosowań konieczna jest detekcja
mowy wykonywana w czasie rzeczywistym, jednak np. w niektórych systemach
ASR warunek ten nie musi być spełniony, - TO U NAS CHYBA NIEKONIECZNE, nie?
1. brakiem założeń związanych z charakterystyką szumu – właściwość ta związana
jest z adaptacyjnością i odpornością na szum, czego konsekwencją jest to, iż
detektor nie może być odporny jedynie na wybrane rodzaje szumu. 

### NORMowe wymagania telekomunikacyjne
Problem detekcji mowy jest w literaturze dobrze rozpoznany. Istnieje wiele norm
specyfikujących algorytmy przeznaczone do stosowania w telekomunikacji m. in. normy
ITU G.729 definiujące algorytm VAD w koderze mowy G.729 [61], ETSI AMR wersje 1 i
2 [43], ETSI AFE [44]. Opracowano także wiele rozwiązań, których dokładność
przewyższa detektory zalecane w normach [153] [170]

### Przebieg działań:
1. Sygnał wejściowy dzielony jest na ramki czasowe o stałej długości L. Długość ramki analizy dobierana jest tak, aby zapewnić możliwość pracy algorytmu w czasie rzeczywistym oraz uwzględnić charakter sygnału mowy (m.in. maksymalny okres podstawowy sygnału mowy). Długość skoku ramki Sa zazwyczaj równa jest L, jednak czasami stosuje się nakładkowanie ramek. 
1. Przetwarzanie wstępne ma za zadanie uwypuklić charakterystyczne dla mowy cechy
sygnału. W tym kroku najczęściej stosuje się jedną lub wiele z wymienionych poniżej
operacji:
   * filtrację za pomocą filtru dolnoprzepustowego [61],
   * redukcję szumu [48] [58] [174],
   * preemfazę,
   * estymatę energii chwilowej – przebiegu TEO (ang. Teager Energy Operator)[183]. 
1. Niezależnie od rodzaju zastosowanej metody podejmowania
decyzji, ramki sygnału zostają sparametryzowane. W zależności od zdolności danego
parametru do podziału danych, zastosowania oraz od algorytmu decyzyjnego, ramki
sygnału parametryzowane są z wykorzystaniem jednego lub wielu parametrów.
Szczegółowy opis parametrów stosowanych w procesie detekcji mowy został umieszczony
w dalszej części tego rozdziału. 
1. Na podstawie wyznaczonych parametrów podejmowana jest decyzja dotycząca
przynależności ramki sygnału do jednej z kategorii (mowa/brak mowy). Sposób
podejmowania decyzji zależny jest od rodzaju zastosowanego algorytmu. W literaturze
można znaleźć podział na trzy podstawowe grupy algorytmów detekcji mowy w zależności
od sposobu analizy sygnału: 
   * adaptacyjne algorytmy progowe analizujące krótkoczasowe
parametry sygnału [103] [104] [197], 
   * algorytmy statystyczne bazujące na modelach
prawdopodobieństw wyznaczonych dla sygnału mowy i sygnałów szumu [112] [170] [28]
[153], 
   * algorytmy oparte na metodach sztucznej inteligencji, np. na metodzie wektorów
nośnych (ang. Support Vector Machine – SVM) [63] [132] [42] [193] [8] [93], 
   * sztucznych
sieciach neuronowych (ang. Artificial Neural Network – ANR) [70], 
   * algorytmy
będące połączeniem powyższych metod [189].
1. W ostatnim kroku detekcji, wykonuje się operację wygładzania decyzji mającą na celu
minimalizację błędu polegającego na klasyfikacji sygnału mowy, jako jej brak.
Wygładzenie uzyskiwane jest poprzez zastosowanie m.in. 
   * ukrytych modeli Markova
(ang. Hidden Markov Model – HMM) [170] 
   * maszyny stanów [28].                                
W tym kroku
zakłada się, iż decyzja podjętą przez klasyfikator dla n-tej ramki analizy zależy wyłącznie
od poprzednich decyzji oraz, że prawdopodobieństwo warunkowe bycia w stanie „brak
mowy” pod warunkiem, że w poprzednim kroku znajdowało się w stanie „mowa” jest
wyższe niż odwrotne prawdopodobieństwo warunkowe [170]. 
***

Inne całkiem fajne źródła: 
* [Artykuł - możliwy do pobrania za pomocą bilblio AGHu](https://www-1sciencedirect-1com-1wu2bf6jy003c.wbg2.bg.agh.edu.pl/science/article/pii/S0167639397000514?via%3Dihub)
* [Super książka po polsku o tym, ale nie mogę znaleźć całej :/](http://hps.biblos.pk.edu.pl/ST/2013/09/100000274580/100000274580_Makowski_AutomatyczneRozpoznawanie.pdf)
* https://pbc.gda.pl/Content/29870/kupryjanow_adam_phd.pdf
[Strona z artykułami o VAD ](https://www.sciencedirect.com/topics/computer-science/voice-activity-detection)
[Zbiór wiedzy jakiegoś tam uniwerku](https://wiki.aalto.fi/pages/viewpage.action?pageId=151500905)
***
![](https://media.giphy.com/media/VXCPgZwEP7f1e/giphy.gif)