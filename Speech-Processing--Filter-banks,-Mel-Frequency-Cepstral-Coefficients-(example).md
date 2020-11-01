Signal -> pre-emphasis filter -> overlapping frams -> Fourier transformat on each frames (or more specifically STFT) -> power spectrum 

***

### Setup 
- .wav sampling frequency 8000 Hz 

sample_rate, signal = scipy.io.wavfile.read('OSR_us_000_0010_8k.wav')  # File assumed to be in the same directory

signal = signal[0:int(3.5 * sample_rate)]  # Keep the first 3.5 seconds

### Pre-Emphasis
- to amplify the high frequencies 