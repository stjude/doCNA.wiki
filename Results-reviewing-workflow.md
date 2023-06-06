The viewer has been designed with main focus on reviewing the results, so it is more a reviewer than just a viewer. 

Initial filtration of the segments is based on segment size and fraction of centromere as specified by sliders on the side panel. Only segments with centromere fraction smaller than set threshold and size bigger than threshold are displayed.

![Filtration and viewing settings](https://github.com/stjude/doCNA/blob/main/examples/Filtration.png)

Additionally, one can manipulate model score threshold, and threshold for diploid segments.

The tasks to perform are grouped within the tabs:

## Genomewide view
### Overall clonal composition _/bed file/_

As an example of result analysis, BALL sample is shown.

![Genomewide view](https://github.com/stjude/doCNA/blob/main/examples/Genomewide_view.png)

Clonality (top), copy number (middle), and score (bottom) are shown for each segment that pass filtering. Note that red stars indicates _inf_ scores. Inferred karyotypes are color coded. Yellow color (chrX) indicates that inferred karyotype does not fit the model, what suggests either wrong diploid reference or more complex history of the segment.

![Clonal composition](https://github.com/stjude/doCNA/blob/main/examples/Clonal_composition.png)

CDF of clonalities and its KDE can reveal clones in the sample.

### Solution review _/par file/_
![Diploid segments](https://github.com/stjude/doCNA/blob/main/examples/Diploid_part.png)
![Diploid segments distribution](https://github.com/stjude/doCNA/blob/main/examples/Diploid_part_dist.png)

More in-depth review of the solution. First, selection of diploid part is shown (left) together with the distribution (right) of the segments' distance to perfect diploid _(cn = 2, ai = 0)_. 

![Solution review](https://github.com/stjude/doCNA/blob/main/examples/Solution_review.png)
![Distribution of distance to model](https://github.com/stjude/doCNA/blob/main/examples/Model_dist_dist.png)

All the segments genomic parameters are displayed on a grid of karyotypes. Segments unexpectedly far from the models have yellow outline. This solution is clearly wrong. Any adjustment to the automatic solution can be tested at "Solution test" tab _/see **Solution optimization**/_.

## LOG
At the moment, entire log file is loaded and displayed. Additional functionality may be added. 

## CNVs
Here all the segments marked as CNVcan be reviewed in full details.

## Solution optimization

This tab runs simple solution optimizer. If after reviewing results at *Genomewide view* tab user decides that adjustments are in order, this tab provide a functionality to test a range of diploid coverage $m_0$. Desired range and resolution can be adjusted with sliders.
The measure of the goodness of the solution is weighted by size cumulative distance of segments to their karyotype model, as shown in the figure below. 

There are two profiles shown: for CNVs (red) and diploid segments. The solution is expected to be at the minima of the profiles. That is karyotypes are close to the models and diploid is close to (2,0). Slider below allows to plot models (top of the page) for any coverage within the range to visually inspect proposed solution. 

![Solution test](https://github.com/stjude/doCNA/blob/main/examples/Solution_test_init.png)

It is possible that there is no diploid, so there is no profile in entire range. Out of three possible minima, $m_0=25.5$ would produce best result, however additional karyotype: _AAB+AABB_, is needed. Re-runnig optimization gives profiles bit easier to interpret.

![Solution test](https://github.com/stjude/doCNA/blob/main/examples/Solution_test_fin.png)

Indeed, it seems that another solution is possible: the genome underwent whole genome duplication and subsequent loss of one allele on multiple chromosomes. Additional information would be needed to resolve this ambiguity.

## Chromosome view

![Chromosome view](https://github.com/stjude/doCNA/blob/main/examples/Chromosome_view.png)

![Segments view](https://github.com/stjude/doCNA/blob/main/examples/Chromosome_view_vaf.png)
![Segments view](https://github.com/stjude/doCNA/blob/main/examples/Chromosome_view_cov.png)

## Report _/experimental/_

UNDER DEVELOPMENT 


As a conclusion of hard work, there is a report generated. The intention is to reasonably merge all adjacent segments marked as CNV and display as well as report as a single segment. All other segments are marked as normal /**AB**/ and processed similarly. 