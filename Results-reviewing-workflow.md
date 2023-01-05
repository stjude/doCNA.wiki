The viewer has been designed with main focus on reviewing the results, so it is more a reviewer than just a viewer. 

Initial filtration of the segments is based on segment size and fraction of centromere as specified by sliders on the side panel. Only segments with centromere fraction smaller than set threshold and size bigger than threshold are displayed.

![Filtration and viewing settings](https://github.com/stjude/doCNA/blob/main/examples/Filtration.png)

Additionally, one can manipulate model score threshold, segments with higher score will be displayed as complex, and segments color intensity scale with "Max clonality score".

The tasks to perform are grouped within the tabs 6:
* Genome view
* LOG
* CNVs
* Solution optimization
* Chromosome view
* Report

## Genome view

## LOG
At the moment, entire log file is loaded and displayed. Additional functionality may be added. 

## CNVs
Here all the segments marked as CNVi or CNVb can be reviewed in full details.

## Solution optimization
This tab runs simple solution optimizer. If after reviewing results at Genome view tab user decides that adjustments are in order, this tab provide a functionality to test a range of diploid coverage $m_0$.    

## Chromosome view
Here individual chromosomes can be reviewed.

## Report /experimental/
As a conclusion of hard work, there is a report generated. 