_Below, there is simplified description of the method, intended as a quick reference to aid with understanding the review workflow, not providing deep insight into all the caveats!_

# General idea
Measured sample is composed of mixture of cells: normal cells that are always diploid and a cancer, potentially non diploid cells. 



The fraction of cancer cells can vary from zero to one. This fraction defines clonality of given CNV (or any other aberration).
$$k \in \langle 0;1 \rangle$$
Based on the above, coverage $m$ / copy number $c_n$ and allelic imbalance $a_i$ can be found in reference to diploid for any karyotype. Given that $a_i$ is a deviation of allele frequency from 0.5 it is sufficient to give either BAF or AAF as they are symmetrical. For demonstration let's consider deletion.

$$m = \left( 2-k \right) {m_0 \over 2}$$

$$a_i = baf - {1\over2} = {{1-k} \over {2-k}} - {1\over 2} = {k \over {2\left(2-k \right)}}$$

On the $\left(c_n,k\right)$ plane karyotype is a piece of a straight line while CNV segment is a point. Assigning karyotype is as simple as finding out which line is closest to the point. The distance itself can be also used to identified segments with complex history as such a segment would be unusually far from any model.


***
**NOTE:** doCNA heavily relays on multipole normal approximations. If, for whatever reason, the assumptions are not fulfilled the method is expected to fail. 
***


# Diploid reference: $m_0$
Finding diploid reference point, is performed in two steps. 
## HE model
First, in order to stratify markers into (near)heterozygus, labeled with E, and others, mostly homozygus, labeled with N, a HE model is fitted to all of the data.

$$\phi\left(b,m\right)=\phi_G\left(m|m_0,\sigma_m\right) \left[\phi_G\left(b|b_0,\sigma_b\right) + \phi_B\left(m,b|l\right)  \right]$$

_G_ and _B_ stands for Gauss and Binomial distributions. Next, each marker is labeled as nondiploid (N) and probably diploid (E) based on the distance to diploid distribution as resulted from the best fit of the model: $\left(m_0, b_0\right)$.
## VAF model
The stratification if further refine with VAF test, that is a convolution of binomial distribution with the experimental coverage distribution

$$\phi (b|b_0) = \sum _m \phi(b|b_0,m)$$ 

where the $\chi^2$ value is used to score _diploidity_. Genomic regions with high $\chi^2$ are marked as not-diploid (U). The genomic regions that are confirmed to be diploid are also analyzed to catch the width of the _baf_ bands relative to theoretical value to be used later.

# Coverage assessment
The coverage, m, is assessed with [Tukey λ distribution](https://en.wikipedia.org/wiki/Tukey_lambda_distribution), where λ is a shape parameter.

# Segmentation and segments profiling
In general terms, segmentation is searching for genomic regions of uniform properties, that is allelic imbalance, coverage and coverage distribution shape: $(\tilde{a}_i, m, \lambda)$, where $\tilde{a}_i$ denotes relative allelic imbalance. Briefly, each chromosome is divided into running windows, within each window those parameters are assessed, each parameter distribution is modeled separately with either single or double gauss distributions and outliers. All possible combinations are next tested to find the one that provide best solution. 

# Model assignment and scoring
Unlike in segmentation step, the absolute allelic imbalance is required here. That is achieved by introducing baf line widening found earlier in VAF test step. As described at the beginning, the model pick is the closest one. However, that does not guarantee that the choice is correct. 
## Model score
The distance to the model can be further analyzed. Under null hypothesis, the observed variation originates from stochastic nature of the process, therefore the expectation is that the distance would follow exponential distribution. However, because segments differ in size, the distance must be adjusted by multiplying by $sqrt{n}$, where $n$ is a number of windows in a segment. Having the distribution, the score is calculated as negative base ten logarithm of survival function $(1 - cdf)$. Assuming correct diploid reference, the segments with high scores, are unusually far from all considered models, what suggests either complex evolutionary history or unmodeled karyotype.

## Clonality score
### Imbalanced segments
The segments that are consider of known model/karyotype, that is the model score is below set threshold, are scored in a similar way as models. However, here the clonality and size of the segment are considered. As before, the expectation is that the noise level, that is the non-zero clonality of diploid region, should drop with the segment size. Thus, the noise level is approximated as linear in log-log scale. The distance from the noise line is further use to score segments, with the use of FDR correction.

### Balanced segments
Segments that are not considered imbalanced, cannot be scored in a same way as imbalanced segments. Those are scored based on coverage only. The coverage is first considered as normally distributed, if the fit does not pass the quality, it is considered as bimodal distribution. The outlier's analysis is performed as desribed.