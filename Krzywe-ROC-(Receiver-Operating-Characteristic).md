### Co to?

1. Krzywa ROC (Receiver Operating Characteristic) jest narzędziem do oceny poprawności klasyfikatora, zapewnia ona łączny opis jego czułości i specyficzności. Ten sposób wspo- magania systemu decyzyjnego jest szeroko wykorzystywany w różnych zastosowaniach, również w diagnostyce medycznej.
1. Krzywa ROC to jeden ze sposobów wizualizacji jakości klasyfikacji, pokazujący zależności wskaźników TPR (True Positive Rate) oraz FPR (False Positive Rate).

### Kiedy stosowane?

Kiedy testy diagnostyczne opierają się na zmiennych ciągłych lub o uporządkowanych kategoriach

Często obserwuje się, że wraz ze wzrostem wartości zmiennej diagnostycznej rosną szanse na wystąpienie badanego zjawiska lub odwrotnie: wraz ze wzrostem wartości zmiennej diagnostycznej maleją szanse na wystąpienie badanego zjawiska. Wówczas przy użyciu krzywych ROC dokonuje się wyboru optymalnego punktu odcięcia, czyli pewnej wartości zmiennej diagnostycznej, która najlepiej dzieli badaną zbiorowość na dwie grupy: (+) w której występuje dane zjawisko i (–) w której dane zjawisko nie występuje.

W teorii - Bardzo przydatna krzywa – niewrażliwa na zagęszczanie próby

***
### Algorytm:

<a href="https://imgbb.com/"><img src="https://i.ibb.co/5Gbqxsy/Przechwytywanie.png" alt="Przechwytywanie" border="0"></a>
***
### Jak przeprowadzić ocenę klasyfikatora?
![](https://glassboxmedicine.files.wordpress.com/2019/02/roc-curve-v2.png?w=576)

The figure above shows some example ROC curves. The AUROC for a given curve is simply the area beneath it.

The worst AUROC is 0.5, and the best AUROC is 1.0.

* An AUROC of 0.5 (area under the red dashed line in the figure above) corresponds to a coin flip, i.e. a useless model.
* An AUROC less than 0.7 is sub-optimal performance
* An AUROC of 0.70 – 0.80 is good performance
* An AUROC greater than 0.8 is excellent performance
* An AUROC of 1.0 (area under the purple line in the figure above) corresponds to a perfect classifier

[Więcej info w tym artykule](https://glassboxmedicine.com/2019/02/23/measuring-performance-auc-auroc/)

[Albo w tym filmie](https://www.youtube.com/watch?v=egTNM8NSa2k&ab_channel=TerryShaneyfelt)
***
### AUC

AUC (ang. area under curve) – wielkość pola pod krzywą ROC mieści się w przedziale < 0; 1 >. Im większe jest pole, tym dokładniej zaklasyfikujemy obiekty do grupy (+) i (–) na podstawie analizowanej zmiennej diagnostycznej. Zatem z tym lepszym skutkiem ta zmienna diagnostyczna może być wykorzystywana jako klasyfikator. Pole AUC, błąd SEAUC i przedział ufności dla AUC wyliczane są w oparciu:

* o metodę nieparametryczną DeLong (DeLong E.R. i inni 1988, Hanley J.A. i Hajian-Tilaki K.O. 1997) - rekomendowane,
* o metodę nieparametryczną Hanley-McNeil (Hanley J.A. i McNeil M.D. 1982),
* o metodę Hanley-McNeil zakładającą dwu-ujemny rozkład wykładniczy (Hanley J.A. i McNeil M.D. 1982) - wyliczną tylko wtedy, gdy grupy (+) i (–) są równoliczne.

***
### Źródła dodatkowe:

* [Film Youtube - proste wyjaśnienie, fajna piosenka na początku XD](https://www.youtube.com/watch?v=4jRBRDbJemM&ab_channel=StatQuestwithJoshStarmer)
* [Film Youtube - podobne, krótkie wytłumaczenie](https://www.youtube.com/watch?v=z5qA9qZMyw0&ab_channel=LuisSerrano)
* [Film Youtube - trochę bardziej rozwinięte](https://www.youtube.com/watch?v=OAl6eAyP-yo&ab_channel=DataSchool)
* [Film Youtube - Machine Learning - ROC in Python](https://www.youtube.com/watch?v=uVJXPPrWRJ0&ab_channel=DataProfessor)
* [Artykuł - bardzo proste wytłumaczenie](https://algolytics.pl/tutorial-jak-ocenic-jakosc-i-poprawnosc-modeli-klasyfikacyjnych-czesc-4-krzywa-roc/)
* [Artykuł (po polsku ) z wytłumaczeniem - tylko wstęp, później opis programu](https://media.statsoft.pl/_old_dnn/downloads/krzywe_roc_czyli_ocena_jakosci.pdf)
* [Bardzo dobry teoretyczny wstęp, przystępnie](https://mathspace.pl/matematyka/receiver-operating-characteristic-krzywa-roc-czyli-ocena-jakosci-klasyfikacji-czesc-7/)
* [Artykuł - teoria + kody w R](http://zsi.tech.us.edu.pl/~nowak/smad/SMAD_roc.pdf)
* [Implementacja w Pythonie](https://www.youtube.com/watch?v=uVJXPPrWRJ0&ab_channel=DataProfessor)

