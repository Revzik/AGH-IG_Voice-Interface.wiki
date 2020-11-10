Preemfaza:
- filtr 1 rzędu
- tworzona celem uwypuklenia składowych wysokoczęstotliwościowych w sygnale mowy (żeby nie zginęły)

**Pre-emphasis** is the first part of a noise reduction technique in which a signal's weaker, higher frequencies are boosted before they are transmitted or recorded onto a storage medium.
Pre-Emphasis filter is useful in several ways:

1. balance the frequency spectrum since high frequencies usually have smaller magnitudes compared to lower frequencies 
1. avoid numerical problems during the Fourier transform operation
1. improve the Signal-to-Noise Ratio (SNR)

The pre-emphasis filter can be applied to a signal x using the first order filter in the following equation:

                                              y(t)=x(t)−αx(t−1)

which can be easily implemented using the following line, where typical values for the filter coefficient (α) are **0.95** or **0.97**, pre_emphasis = 0.97:

emphasized_signal = numpy.append(signal[0], signal[1:] - pre_emphasis * signal[:-1])


