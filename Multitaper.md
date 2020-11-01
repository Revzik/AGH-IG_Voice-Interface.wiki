### Co to jest?

Multitaper method is a technique developed by David J. Thomson to estimate the power spectrum SX of a stationary ergodic finite-variance random process X, given a finite contiguous realization of X as data. It is one of a number of approaches to spectral density estimation.

***

### Dlaczego on a nie STFT/DFT itd.?

Mniej szczegółowo, ale za to te najważniejsze szczegóły widma sygnału są bardziej widoczne. 

![](https://lh3.googleusercontent.com/proxy/E1W5r7gn3Pt82bj8Wx0jGKoN7awx0s2zCa3wTr4Xi0fu70oTXEJfz12rFQBi0pEojyIol2D6a9sa5Q-WX8GBRqxdXCtOcUKa3K8Z4ls)

The multitaper method overcomes some of the limitations of conventional Fourier analysis. When applying the Fourier transform to extract spectral information from a signal, we assume that each Fourier coefficient is a reliable representation of the amplitude and relative phase of the corresponding component frequency. This assumption, however, is not always valid. For instance, a single trial represents only one noisy realization of the underlying process of interest. A comparable situation arises in statistics when estimating measures of central tendency i.e., it is bad practice to estimate qualities of a population using individuals or very small samples. Likewise, a single sample of a process does not necessarily provide a reliable estimate of its spectral properties. Moreover, the naive power spectral density obtained from the signal's Fourier transform is a biased estimate of the true spectral content.

These problems are often overcome by averaging over many realizations of the same event. However, this method is unreliable with small data sets and undesirable when one does not wish to attenuate signal components that vary across trials. Instead of ensemble averaging, the multitaper method reduces estimation bias by obtaining multiple independent estimates from the same sample. Each data taper is multiplied element-wise by the signal to provide a windowed trial from which one estimates the power at each component frequency. As each taper is pairwise orthogonal to all other tapers, the windowed signals provide statistically independent estimates of the underlying spectrum. The final spectrum is obtained by averaging over all the tapered spectra. Thomson chose the Slepian or discrete prolate spheroidal sequences as tapers since these vectors are mutually orthogonal and possess desirable spectral concentration properties (see the section on Slepian sequences). In practice, a weighted average is often used to compensate for increased energy loss at higher-order tapers.


***
### Porównanie Wavelet/Multitaper/Pepisode

[Artykuł](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2839452/)

![](https://www.ncbi.nlm.nih.gov/corecgi/tileshop/tileshop.fcgi?p=PMC3&id=807251&s=20&r=1&c=1)

![](https://www.ncbi.nlm.nih.gov/corecgi/tileshop/tileshop.fcgi?p=PMC3&id=807272&s=20&r=1&c=1)


***
### Algorytm

![](https://raphaelvallat.com/images/tutorials/bandpower/prerau_article.jpg)
***
### Źródła dodatkowe:
* [Artykuł - Multitaper MFCC and PLP features for speaker verification using i-vectors](https://www-1sciencedirect-1com-1wu2bf6jy0058.wbg2.bg.agh.edu.pl/science/article/pii/S0167639312000994?via%3Dihub)
* [Krótki film na Youtubie](https://www.youtube.com/watch?v=OBwnmiVT9TE&ab_channel=MikeXCohen)
* [Dłuższy film na Youtubie](https://www.youtube.com/watch?v=qIlVpZB4u8A&ab_channel=MikeXCohen)
* [Youtube - analiza kodu matlab](https://www.youtube.com/watch?v=jjEjkXLLDJU&ab_channel=PrerauLab)