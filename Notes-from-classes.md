It will be here soon, trust me
***


![](https://media.giphy.com/media/LqW9dLVjQm3cs/giphy.gif)


###  Projektowe 1 - 14.10.2020 r.  


***
- nie rozpatrujemy w tym interfejsie sztucznej inteligencji 
- robimy wejście i wyjście do interfejsu, tak aby nasz algorytm mógł zsyntezować mowę polską 

***
### OBSZAR 1: analiza sygnału 

- ważny jest stosunek sygnału do szumu (sygnały nie będą maskowane) 
- częstotliwość próbkowania sygnału **8 kHz**
- **BARDZO WAŻNA RZECZ** - usuwanie wartości średniej z sygnału mowy, ponieważ nie znamy całego sygnału ciagłego, tylko za średnia  uznajemy średnia z ramki czasu 
- skalowanie:
    1. do wartości średniej RMS (POLECA)
    1. do wartości szczytowej - chroni przed clipping i przesterowaniem 
- preemfaza - zabieg polegający na zwiększeniu skłądowych wysokich częstotliwości kodowanego fonicznego sygnału analogowego, celem zmniejszenia składowych szumu kwantyzacji o częstotliwości leżące w zakresie fonicznego sygnału analogowego (**FILTR PIERWSZEGO RZĘDU - UWYPUKLENIE W SYGNALE MOWY SKŁADOWYCH O WYŻSZYCH CZĘSTOTLIWOŚCIACH**) samogłoski - wysokie f, spółgłoski - niskie f 
- **algorytm detekcji aktywności mówcy** - jest sygnał mowy/ nie ma sygnału mowy - **TRZEBA SIĘ ZASTANOWIĆ JAKI SYSTEM AKTYWNOŚĆI MÓWCY**
- ramkowanie i okienkowanie - **25 -30 ms** wynika z bezwładności kanału głosowego i grupy fonetycznej języka polskiego 
- okno do transformat - **Hamminga**
- parametryzacja sygnału: MFCC, HFCC **WEJŚCIE DO INTERFACE** 
1. MFCC - parametry cepstralne w melowej skali częstotliwości **SAMI PISZEMY** zwalidujemy sobie jak nasz algorytm sobie radzi 

> Na czym to polega?
Jeżeli mamy mowe w sygnale to jest: preemfaza -> okinkowanie -> fft -> widmo liniowe -> nakładamy na to bank filtrów melowych (jest stały od 12/14 - 20 kilku. Najlepiej sprawdzić w przedziale 14-24). Filtry melowe mają różne kształty - **możemy zostawić trójkątne**. W skali mel częstotliwości i filtry maja taką samą szerokość, w niskich f wąsko traktują sygnał, w średnich f narastają. Przyjmujemy stałe pasmo (4kHz), szafrowanie banikem filtrów pozwala nam sprawdzić, czy warto ten filtr zmniejszać lub zwiekszać.

> Co robimy z sygnałem?
Przemnażamy widmo razy kształt obwiedni danego kształtu filtru - mamy jededen współczynnik (to się nazywa widmo melowe) -> potem logarytmowanie -> odwrotna transformata cosinusowa -> mamy współczynniki melowe w danej ramki czasu 

2. HFCC - zmodyfikowane paramtry HFCC innaczej jest szerokość filtrów melowych - zależy od częstotliwości środkowej. W zakresie od 0,1 Hz do 6,5 kHz 

- współczynniki cepstralne - normowanie histogramów - **BARDZO WAŻNE PRZY SKALOWANIU I NORMALIZACJI RMS W DZIEDZINIE CZASU **, dobrze działają **dyskretne/ukryte modele Markova**


***
Uczenie i rozpoznawanie jesdnostek fonetycznych:
- różne techniki, bo różna szybkość mowy 
- marszczenie czasowe - **DTW (POLECA SAMEMU NAPISAĆ)**
- rozpoznawanie komend - może być w oparciu o metody probabilistyczne **Gaussian Mixture Model ** (podstawowa wersja - porównywanie rozkładów do ciągu uczącego) 

**WAŻNE ZROBIC SAMEMU MFCC, HFCC - DTW NIEKONIECZNIE. Można korzystać z gotowców ale ważne, żeby jak się da pisać samemu. **

***
### OBSZAR 2: Synteza sygnału 
- mamy dwie opcje:
  1. sygnał od razu do rozpoznawania 
  1. sygnał -> synteza (bank fonemów) -> rozpoznawanie 
- mamy nagrania -> **przepróbkowanie (do 8 kHz)** -> stosujemy **25%** nakładkowania -> szerokość okna **25-30ms**
- fukncja rozpoznawania wykreowywania dźwięczności ramiki - rozpoznajemy poprzez obecność **tonu podstawowego** f0 (funkcja autokorelacji w dziedzinie czasu - **NAJLEPSZE !**)
- LPC - liniowe kodowanie predykcyjne - **rząd filtru 10** (wystarczy) 
- z LPC mamy: współczynniki predykcji, wzmocnienie oraz czy dźwieczny, czy bezdźwięczny

***

## Projektowe 2 - 28.10.2020 r.
Jeszcze raz zabierz mnie do pierwszej łzy traararararar XDXD

SYNTEZA:
- nagrania w wav (audio nagrania) -> przepróbkowanie do 8kHz (warto pamiętać o filtrach antyalisingowych)
- przepróbkowywanie - downsampling (filtr dolnoprzepustowy 8kHz -> sprawdzamy krotność - co którą próbkę mamy zabrać) **MOŻNA UŻYĆ GOTOWEJ FUNKCJI, ALE JAK NIE ROBILIŚMY TO WARTO !**
- **odejmowanie wartości średniej z sygnału WAŻNE ** od każdej próbki 
- wykrycie czy dana ramka jest dźwięczna czy bezdźwięczna - ton krtaniowy (metoda autokorelacji) 

***
JAK ZROBIĆ AUTOKORELACJE ?
korelacja własna - autokorelacja 

Sygnał zawiera n próbek - całka (autokorlacja)
- normowanie (dzielenie przez ilość sum) **ZALECA PRZEZ ILOŚĆ SUM !!!**
- patrzymy na pierwszy pik (sprawdzamy co do czasu) wtedy tam jest f0 0 dźwięczna (1 - dżwieczna, 0 - bezdźwięczna)
- trzeba **LPC** - chcemy uzyskać obwiednie widmową f od t 
- LPC ustalenie transmitancji, czyli po prostu filtracja w dziedzinie czasu (RZĄD FILTRA 10) ZANIM PRZESUNIEMY RAMKE ROBIMY LPC 
- w prostym systemie do syntezowania nie przechowuje się pojedynczych fonemów (tego co odpowaida w mowie pisanej literom). W Polce transkrypcja fonetyczna odbywa się na dwóch systemach IPA i SAMPA. Delikatne różnice jak ten zapis powstaje - system taki jak na dworcach kolejowych. 
- **my syntezujemy całe słowa**
- odsłuchiwanie -> pobieranie z danego katalogu macierz i odtwarzamy w taki sposób, że wykonujemy **filtrację syntetycznego pobudzenia **: 

**xs(n) = wzmocnienie * pobudzenie** (dzwięczny/bezdzwieczny) (- korekty: ewentualnie, jak nie bedzie działać)


***
> ROZPOZANWANIE propozycje Kłaczyńskiego 
- mamy sygnały nagrane:
1. przetwarzeanie wstępne 
   -> przepróbkowanie do 8 kHz 
   -> usówanie wartości średniej z nagrania 
   -> skalowanie, albo wastość szczytowa albo RMS (chcemy aby system był niezależny do głośności) 
   -> preemfaza - filtr pierwszego rzędu 
2. prosty algorytm detekcji aktywności mówcy - opcjonalnei (wykrywanie czy ktoś mówi czy nie) 
3. ramkowanie frame - 25 - 30 ms (okno Hamminga)
4. obrazy STFT, multitaper, **MFCC**,HFCC
   Jeśli mamy ramke czasu  -> robimy FFT -> na to widmo nakładamy flitry (mogą być filtry trójkątne i inne też) -> mnożenie wartości widma z danej ramki razy konkretna wagę z filtra i sumuje się i przetrzymuje jako wartość współczynnika (jeżeli w banku bedzie 14 filtrów to bedziemy mieć wektor o 14 współczynnikach)  

**5.JAKI SYSTEM ROZPOZNAWANIA PRZYJĄĆ? MAMY POMYŚLEĆ**

DTW - poczytać ważne, jak to poczytamy to będziemy widzieć jaka technika rozpoznawania:
- analiza statystyczna dąży do GMM
- czy probabilistyczne HMM
- zwykły klasyfikator -> bramka sprawdzająca wartości współczynników po zsumowaniu 


***
# Synteza:



założenia - syntezę wykonujemy dla każdej osoby osobno!
wykonujemy subiektywną ocenę, czy synteza działa

1) RAMKOWANIE - funkcja windowing u nas
2) AUTOKORELACJA dla każdej ramki - z notebooków, w celu wyznaczenia tonalności. Jeżeli pierwsze maximum znajduje się w przedziale odpowiadającym częstotliwości ludzkiej mowy, to pobudzenie tonalne, jeżeli nie, to szumowe. Zwracamy boolean czy pobudzenie szumowe czy tonalne. Zakresy fmin fmax można wpipczyć do konfiga.
3) LPC dla każdej ramki - liczymy LPC dla 10 filtrów predykcji (ilość filtrów może być w konfigu) czy tam wielomian 10 stopnia
4) Zapisanie tonalności + LPC do jakiejś macierzy (albo skonstuować macierz - tonalność zapisać na indeksie 0 jako wartość 0 lub 1 i dokleić do tego wektor LPC; albo stworzyć klasę np. SynthFrame, która by miała zmienną boolean tonal oraz tablicę na wartości LPC i zrobić listę takich SynthFrame)
5) xs(n)= wzmocnienie * pobudzenie + ew. korekty
(ramka dźwięczna to pobudzenie tonalne, ramka bezdźwięczna to pobudzenie tonowe)


