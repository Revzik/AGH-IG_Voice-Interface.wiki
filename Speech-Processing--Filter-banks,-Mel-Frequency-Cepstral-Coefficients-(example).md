Signal -> pre-emphasis filter -> overlapping frams -> Fourier transformat on each frames (or more specifically STFT) -> power spectrum 

***

### Setup 
- .wav sampling frequency 8000 Hz 

sample_rate, signal = scipy.io.wavfile.read('OSR_us_000_0010_8k.wav')  # File assumed to be in the same directory

signal = signal[0:int(3.5 * sample_rate)]  # Keep the first 3.5 seconds

### Pre-Emphasis
- to amplify the high frequencies 
emphasized_signal = numpy.append(signal[0], signal[1:] - pre_emphasis * signal[:-1])

###Framinig
- po preemfazie musimy rozdzielić sygnał na krótkoczasowe ramki. Robimy to dlatego, że częstotliwość w sygnale zmienia sie w czasie, więc w większości przypadków nie ma sensu przeprowadzać transformacji Fouriera w całym sygnale, ponieważ z czasem stracilibyśmy kontur częstotliwosciowy sygnału. Dlatego wykonując transformację Fouriera w tej krótkiej ramce czasowej, możemy uzyskać dobre przybliżenie konturów częstotliwości sygnału poprzez konkatenację sąsiednich ramek.

U NAS RAMKA 
mamy nagrania -> przepróbkowanie (do 8 kHz) -> stosujemy 25% nakładkowania -> szerokość okna 25-30ms
