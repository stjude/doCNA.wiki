# doCNA - mathematical model based decomposition of Whole Genome Sequencing data decomposition into regions of different Copy Number status 

## How to install

## Brief description
After initial filtration, the script extracts parameters of diploid state as a reference point. The genome, except sex chromosome, is next divided into segments of uniform CNV status. In the last step CNV types are assigned to each of the segments in regard to this reference. 

For a detail description of the method, please refer to the: TBP. In general it is strongly encourage to learn about details of the method.

## Running the script
```
usage: __main__.py [-h] [-s SAMPLE_NAME] [-n NO_PROCESSES] -i INPUT_FILE
                   [-c CONFIG] [-l {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}]
                   [-r] [-m0 COVERAGE_DIPLOID] [-v]

Scan chromosomes in search for non-HE segments. Assigns copy numbers if can.

optional arguments:
  -h, --help            show this help message and exit
  -s SAMPLE_NAME, --sample_name SAMPLE_NAME
                        Input sample name. Default: from file name.
  -n NO_PROCESSES, --no_processes NO_PROCESSES
                        Number of processes. Default: 1
  -i INPUT_FILE, --input_file INPUT_FILE
                        Name of the input file with alleles' counts.
  -c CONFIG, --config CONFIG
                        INI file with parameters
  -l {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}, --level {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}
                        Level of verbosity for std.err logger.
  -r, --report_solutions
                        Generate report with all solutions.
  -m0 COVERAGE_DIPLOID, --coverage_diploid COVERAGE_DIPLOID
                        Coverage of diploid.
  -v, --version         Print version
```
## Input files format

### The input file

The input file with read counts, _-i_, is expected to contain five columns:
* chrom: chromosome name
* position: genomic position
* reference_count: count of reads with reference 
* alternative_count: count of reads with non-reference 
* Type: Type of non-referencness. Only SNP are used.

The exact names of the columns can be specified in the config file, in the [InputColumns] section.


Besides the above, script expects two more files with genomic data: cyto-bands and list of SuperGood markers, unless it is specified not to filter (_-f False_) input file. Files names must be specified in [Input] section of the config file.

### Cyto-band file

File is expected to contain five, tab delimited, columns:
* '#chrom': name of the chromosome
* chromStart: start position
* chromEnd: end position
* name: name of the cyto band; for example p36.33
* gieStain: intensity of the band, 'acen' is for centromere.

### SuperGood markers file

File is expected to contain two, tab delimited, columns: 
* chromosome name
* genomic position

The names of those files can be altered by editing configuration file, the [Input] section.

## Output files

Script can output 5 files: found CNA segments, processed data, detailed log, runs and all considered solutions (refer to ... for detailed explanation).

### CNA segments _{sample_name}.bed_

Found CNA segments are reported in a format of BED file, with 7 columns. First three describe genomic range (chromosome, start, end) followed by estimated parameters: allelic imbalance, coverage, copy number, model, distance to model, model score, clonality, clonality score, distance to noise, cytobands, centromere fraction, call. 

###  Processed data _{sample_name}.dat_

File contains input count data, filtered through SG markers list, unless specified otherwise, with 3 additional columns: coverage, vaf and assigned symbol E, N, or U. Useful for papardelle plot.

### Detailed log _{sample_name}.log_

Contents of this file is self-explanatory. 

### Solutions _{sample_name}.solutions_

File reports all found solutions for each run. Intended as an aid in more in-depth analysis of complex cases.

### Parameters _{sample_name}.par_

Genome-wide parameters are dumped into this file. 