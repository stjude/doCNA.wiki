_Below, there is simplified description of the method, intended as a quick reference to aid with understanding the review workflow, not providing deep insight into all the caveats!_

# General idea
The sample is composed of mixture of cells: normal cells that are always diploid and a cancer, potentially non diploid cells. The fraction of cancer cells with given CNV can vary from zero to one. 

$$k \in \langle 0;1 \rangle$$

The doCNA starts with allele counts (1 in the algorithm outline figure below) at predefined positions. 

![Algorithm outline](https://github.com/stjude/doCNA/blob/main/examples/algorithm_layout.png)

Given that $a_i$ is a deviation of allele frequency from 0.5 it is sufficient to give either BAF or AAF as they are symmetrical. For demonstration let's consider deletion.

$$m = \left( 2-k \right) {m_0 \over 2}$$

$$a_i = baf - {1\over2} = {{1-k} \over {2-k}} - {1\over 2} = {k \over {2\left(2-k \right)}}$$

In this way the functional dependence of $a_i$ and $c_n$ on fraction/clonality $k$ can be determined for each of the karyotype. Mathematically, clonality is a parameter. 


***
**NOTE:** doCNA heavily relays on multipole normal approximations. If, for whatever reason, the assumptions are not fulfilled the method is expected to fail. 
***


# Diploid reference: $m_0$
First step is to find diploid reference, that is parameter $m_0$, as $a_i = 0$ by definition. It is performed in two steps. 
## HE model (2 in the algorithm outline)
First, in order to stratify markers into (near)heterozygus, labeled with E, and others, mostly homozygus, labeled with N, a HE model is fitted to all of the data.

$$\phi\left(b,m\right)=\phi_G\left(m|m_0,\sigma_m\right) \left[\phi_G\left(b|b_0,\sigma_b\right) + \phi_B\left(m,b|l\right)  \right]$$

_G_ and _B_ stands for Gauss and Binomial distributions. Next, each marker is labeled as nondiploid (N) and probably diploid (E) based on the distance to diploid distribution as resulted from the best fit of the model: $\left(m_0, b_0\right)$.
## VAF model (3 in the algorithm outline)
The stratification if further refine with VAF test, that is a convolution of binomial distribution with the experimental coverage distribution

$$\phi (b|b_0) = \sum _m \phi(b|b_0,m)$$ 

where the $\chi^2$ value is used to score _diploidity_. Genomic regions with high $\chi^2$ are marked as not-diploid (U). The genomic regions that are confirmed to be diploid are also analyzed to catch the width of the _baf_ bands relative to theoretical value to be used later.

# Coverage assessment
The coverage, m, is assessed with [Tukey λ distribution](https://en.wikipedia.org/wiki/Tukey_lambda_distribution), where λ is a shape parameter.

# Segmentation (4 and 5 in the algorithm outline)
In general terms, segmentation is searching for genomic regions of uniform properties, that is allelic imbalance, coverage and coverage distribution shape: $(\tilde{a}_i, m, \lambda)$, where $\tilde{a}_i$ denotes relative allelic imbalance. Briefly, each chromosome is divided into running windows, within each window those parameters are assessed, each parameter distribution is modeled separately with either single or double gauss distributions and outliers. All possible combinations are next tested to find the one that provide best solution. 

#Segments profiling (6 in the algorithm outline)
Unlike in segmentation step, the absolute allelic imbalance is required here. That is achieved by introducing baf line widening found earlier in VAF test step. The coverage is estimated as describe above, with Tukey distribution.

#Dipoloid segments
With genome segmented and segments profiled, the next step is to stratify them into diploid and non diploid. The base of stratification is the distance of segments to perfect diploid: $(c_n = 2, a_i = 0)$. Obviously segments closer to diploid than the threshold determined by given alpha and estimated distance distribution. Under null hypothesis, that the observed variation originates from stochastic nature of the process, therefore the expectation is that the distance would follow exponential distribution. However, because segments differ in size, the distance must be adjusted by multiplying by $sqrt{n}$, where $n$ is a number of windows in a segment. Having the distribution, the score is calculated as negative base ten logarithm of survival function $(1 - cdf)$.

#Karyotyping (7 in the algorithm outline)
Segments far, in a sense described above, from diploid are considered CNVs. The karyotyped is inferred by finding the model that the segment is closest to, however, that does not guarantee that the choice is correct. The distance to the model can be further analyzed. Under null hypothesis, the observed variation originates from stochastic nature of the process, therefore the expectation is that the distance would follow exponential distribution. However, because segments differ in size, the distance must be adjusted by multiplying by $sqrt{n}$, where $n$ is a number of windows in a segment. Having the distribution, the score is calculated as negative base ten logarithm of survival function $(1 - cdf)$. Assuming correct diploid reference, the segments with high scores, are unusually far from all considered models, what suggests either complex evolutionary history or unmodeled karyotype.

