# Mel-Frequency Cepstral Coefficients


***
### Podstawowe Informacje
[Wykład PG o ASR](https://sound.eti.pg.gda.pl/student/amowy/AM_07_ASR.pdf)

Parametry mel-cepstralne (ang. MFCC – MelFrequency Cepstral Coefficients) to parametry
szeroko stosowane w akustyce mowy oraz w
kompresji sygnałów fonicznych. Powstają z
cepstrum sygnału przedstawionego w skali
melowej (mel-cepstrum).

Sygnał dzielony na okna wg zadanego algorytmu
(fonemy, głoski, wg energii itd.)
*  Jeden filtr melowy – jeden prążek – jeden
współczynnik – jeden parametr mel-cepstralny
*  Transformata kosinusowa logarytmów
współczynników uzyskanych z filtracji sygnału, tak
jakby były nowym sygnałem

<a href="https://bbcode0.com" target="_blank"><img src="https://cdn1.bbcode0.com/uploads/2020/11/1/5bc682f977eda8132f7024a34d1202ef-full.png" border="0"/></a>

Skalę melową uzyskuje się poprzez filtrację sygnału bankiem
filtrów o charakterystyce trójkątnej.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Hnfd8wF/Przechwytywanie.png" alt="Przechwytywanie" border="0"></a>
K- ty współczynnik mel-cepstralny odpowiada zawartości ktego pasma. Zazwyczaj liczba pasm wynosi od 12 do 20.

Cechy:
1. Wektor parametrów mel-cepstralnych to
wektor współczynników cepstrum w
odpowiednich pasmach melowych
1. Mają za zadanie odzwierciedlać naturalną
odpowiedź układu słuchowego na
pobudzenie dźwiękami mowy
1. Parametry mel-cepstralne cechuje mała
wrażliwość na szum
1. Są często wykorzystywane przy
rozpoznawaniu mowy


***

### Przebieg działań algorytmu:

[Bardzo fajna strona porównująca Wavenet, MFCCs, UMAP, t-SNE and PCA](https://medium.com/@LeonFedden/comparative-audio-analysis-with-wavenet-mfccs-umap-t-sne-and-pca-cb8237bfce2f)
[Link do wyników użytych algorytmów - można się pobawić i powybierać paramerty ](http://doc.gold.ac.uk/~lfedd001/three/demo.html)

1. Computing the fourier transform of our audio data, which takes our time domain signal and turns it into a frequency domain signal. This computed by the fast fourier transform, which is an incredibly important algorithm of our time.
1. Take the power spectrum from the frequencies we just computed and apply the Mel-Filterbank to it. This is as simple as summing the energies in each filter. The Mel-Frequency scale relates to perceived frequency of a pre tone compared to it’s actual measurement of the pitch; we are much better at noticing small perturbations in lower frequencies that we are at high frequencies. Applying this scale to the power spectrum closer relates the features to what Humans actually perceive.
1. compute the logarithm on each of the filtered energies, which is motivated by human hearing that doesn’t perceive loudness in a linear scale. This means if the sound is loud to begin with, large variations in volume won't sound that different.
1. compute something called the cepstrum. A cepstrum is the spectrum of a spectrum. In english, that means to compute the Discrete Cosine Transform (DCT) of the log filterbank energies, which gives us the periodicity of the spectrum, which shows us how quickly the frequencies themselves are changing. The DCT is a similar transform the the fourier transforms, but the DCT only returns values that are real numbers (floating point) where the DFT returns a complex signal of imaginary and real numbers.

***

### Inne źródła
[Filmik na jutubach wyjaśniający temat ](https://www.youtube.com/watch?v=4_SH2nfbQZ8&ab_channel=ValerioVelardo-TheSoundofAI)

[Bardzo przystępne wytłumaczenie](https://medium.com/prathena/the-dummys-guide-to-mfcc-aceab2450fd)

[Odpowiedź na pytanie - jakich cech oprócz MFCC można używać do identyfikacji sygnału?](https://www.researchgate.net/post/What_is_Mfcc_and_how_to_know_which_part_of_signal_mfc_coefficient_are_important_to_train_a_neural_network_model)

