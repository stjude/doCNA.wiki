The viewer has been designed with main focus on reviewing the results, so it is more a reviewer than just a viewer. 

Initial filtration of the segments is based on segment size and fraction of centromere as specified by sliders on the side panel. Only segments with centromere fraction smaller than set threshold and size bigger than threshold are displayed.

![Filtration and viewing settings](https://github.com/stjude/doCNA/blob/main/examples/Filtration.png)

Additionally, one can manipulate model score threshold, segments with higher score will be displayed as complex, and segments color intensity scale with "Max clonality score".

The tasks to perform are grouped within the tabs 6:

## Genome view
### Overall clonal composition
![Clonal composition](https://github.com/stjude/doCNA/blob/main/examples/Clonal_composition.png)

Clonality (top), copy number (middle), and score (bottom) are shown for each segment that pass filtering. Note that scores for balanced and imbalanced regions are on separate scales, on the right and on the left respectively. Inferred karyotypes are color coded.
The expected here is to see rather significant portions of chromosomes marked as same karyotype with very similar clonalities. Comparing clonalities of CNVs at different chromosomes, reveals clonal composition of the sample.

### Solution review
![Solution review](https://github.com/stjude/doCNA/blob/main/examples/Solution_review.png)

More in-depth view of sample segmentation and karyotyping can be gain from the analysis of $a_i = a_i (m)$ plot. It is expected to see the segments, represented as dots, in a very close proximity of the lines indicating $a_i (m)$ dependence for each of the considered models. Please keep in mind that in default run, there are virtually no tetraploid models. The diploid segments should crowd near $(m = m_0, a_i \approx 0)$ point. Any adjustment to the automatic solution can be tested at "Solution test" tab _/see **Solution optimization**/_.

### Scoring review
![Scoring review](https://github.com/stjude/doCNA/blob/main/examples/Scoring_review.png)

Scoring in its core is outlier analysis, thus first the distributions of normal populations should be reviewed /_bottom two CDF plots_/. The top scatter plot puts together all segments. Imbalanced segments are represented as black dots and are expected to spread along the black solid line that represents noise level in normal population. What is consider a CNV is marked in dark red. In the same figure the balanced regions are plotted in gray. 


## LOG
At the moment, entire log file is loaded and displayed. Additional functionality may be added. 

## CNVs
Here all the segments marked as CNVi or CNVb can be reviewed in full details.

## Solution optimization
![Solution test](https://github.com/stjude/doCNA/blob/main/examples/Solution_test.png)

This tab runs simple solution optimizer. If after reviewing results at Genome view tab user decides that adjustments are in order, this tab provide a functionality to test a range of diploid coverage $m_0$. Desired range of $m_0$ can be set with sliders and viewed below. The resolution is set with **Step**. Please note, that run time is proportional to **# points** at which solution is calculated.
The measure of the goodness of the solution is cumulative distance of segments to their kariotype model, as shown in the figure below. The good solution is expected to be within one of the local minima that are listed in box below. Slider allows to plot models for any coverage within the range to visually inspect proposed solution.  

## Chromosome view
![Chromosome view](https://github.com/stjude/doCNA/blob/main/examples/Chromosome_view.png)



## Report _/experimental/_
As a conclusion of hard work, there is a report generated. The intention is to reasonably merge all adjacent segments marked as CNV and display as well as report as a single segment. All other segments are marked as normal /**AB**/ and processed similarly. 