Measured sample is composed of mixture of cells: normal cells that are always diploid and a cancer, potentially non diploid cells. The fraction of cancer cells can vary from zero to one. This fraction defines clonality of given CNV (or any other aberration).
$$k \in \langle 0;1 \rangle$$
Based on the above, coverage $m$ / copy number $c_n$ and allelic imbalance $a_i$ can be found in reference to diploid for any karyotype. Given that $a_i$ is a deviation of allele frequency from 0.5 it is sufficient to give either BAF or AAF as they are symmetrical. For demonstration let's consider deletion.
$$m = \left( 2-k \right) {m_0 \over 2}$$
$$a_i = baf - {1\over2} = {{1-k} \over {2-k}} - {1\over 2} = {k \over {2\left(2-k \right)}}$$
On the $\left(c_n,k\right)$ plane karyotype is a piece of a straight line while CNV segment is a point. Assigning karyotype is as simple as finding out which line is closest to the point.