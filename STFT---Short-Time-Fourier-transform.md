
### Co to STFT?

STFT - krótkoczasowa transformata Fouriera - polega na podziale sygnału na ramki, następnie przemnożeniu każdego fragmentu przez funkcję okna i wyznaczenie DFT każdego z odcinków. Dane wyjściowe umieszczone są w macierzy.


[Wykład z notatkami o STFT](http://wazniak.mimuw.edu.pl/index.php?title=Laboratorium_wirtualne_1/Modu%C5%82_5_-_%C4%87wiczenie_5)

Krótkoczasowa transformata Fouriera (STFT – Short-Time Fourier Transform) stanowi wzorcowy przykład algorytmu analizy czasowo-częstotliwościowej. Umożliwia ona wydobycie z sygnału informacji o tym, jak zmienia się jego widmo w czasie, czyli jednoczesną obserwację jego właściwości zarówno w dziedzinie czasu jak i częstotliwości. Wycinek sygnału (blok próbek o rozmiarze L) przeznaczony do analizy jest sukcesywnie dzielony na segmenty, z których każdy podlega analizie widmowej niezależnie. Podobnie jak w przypadku tradycyjnym, aby usunąć gwałtowne zmiany (cięcia) sygnału na krańcach przedziałów, stosuje się różne okna czasowe w odniesieniu do wspomnianych segmentów. Przesuwając okno w czasie, wzdłuż sygnału, wyznacza się jego zawartość widmową wewnątrz przedziału czasowego, którego długość jest określona szerokością okna.


***

[Wykład PG](https://sound.eti.pg.gda.pl/student/amowy/AM_08_przetwarzanie.pdf)
<a href="https://ibb.co/x3wF7xC"><img src="https://i.ibb.co/wY8cz50/Przechwytywanie.png" alt="Przechwytywanie" border="0"></a>

Co to oznacza?
Kształt okna czasowego, rozmieszczonego w pozycji (\tau, \xi)\, na płaszczyźnie t/f odgrywa kluczową rolę w przypadku STFT. Iloczyn szerokości okna w dziedzinie czasu i szerokości okna w dziedzinie częstotliwości, jest wielkością stałą dla danego okna. Stąd też, poprawiając rozdzielczość w dziedzinie czasu, będziemy ją pogarszać w dziedzinie częstotliwości i odwrotnie. Zatem szerokość okna wybierana jest na drodze kompromisu. Interpretacja położenia okna czasowo-częstotliwościowego na płaszczyźnie t/f przedstawiona jest na rysunku poniżej.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/JBqYk7W/Przechwytywanie.png" alt="Przechwytywanie" border="0"></a>

***
### Algorytmy w pythonie STFT
[1](https://tbnsilveira.info/2019/02/23/finding-cyclic-patterns-a-tutorial-on-how-to-implement-stft-in-python/)

[2](https://www.coursera.org/lecture/audio-signal-processing/stft-N8Trk)

[3](https://kevinsprojects.wordpress.com/2014/12/13/short-time-fourier-transform-using-python-and-numpy/)
***
### Dodatkowe źródła:

[Youtube - całkiem fajny film, krótki!](https://www.youtube.com/watch?v=T9x2rvdhaIE&ab_channel=MikeXCohen)

[Youtube - porównanie z DFT, dłuższy, ale fajnie wytłumaczony](https://www.youtube.com/watch?v=-Yxj3yfvY-4&ab_channel=ValerioVelardo-TheSoundofAI)