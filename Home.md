# doCNA - sensitive detection of Copy Number Alteration in single sample WGS data 


## Brief description
Script first analyses the input WGS data, extracting basics parameters of the data. Those parameters are used later to meaningfully segment each of the chromosomes (except sex chromosomes) into fragments of different CNA status. Currently, the analysis is limited to three models: copy gain, copy loss and copy neutral loss of heterozygosity.

For a detail description of the method, please refer to the: TBP. In general it is strongly encourage.

## Running the script

Usage: __main__.py [-h] [-s SAMPLE_NAME] -i INPT_FILE [-f FILTER_MARKERS] [-n NO_PROCESSES] [-c CONFIG] [-a ASSEMBLY] [-v {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}] [-m MEDIAN_COVERAGE] [-r]

Scan chromosomes in search for non-HE segments. Assigns copy numbers if can.

optional arguments:

  -h, --help            show this help message and exit

  -s SAMPLE_NAME, --sample_name SAMPLE_NAME
                        Input sample name. If not specified, sample name is infered from the input file name.

  -i INPT_FILE, --inpt_file INPT_FILE
                        Input file name or path to the file.

  -f FILTER_MARKERS, --filter_markers FILTER_MARKERS
                        Filter supplied markers to use only SuperGood. Default: True.

  -n NO_PROCESSES, --no_processes NO_PROCESSES
                        Number of processes to use. Default: 1

  -c CONFIG, --config CONFIG
                        INI file with parameters for the run of the script.

  -a ASSEMBLY, --assembly ASSEMBLY
                        Name of the assembly.

  -v {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}, --verbosity_stderr {DEBUG,INFO,WARNING,ERROR,CRITICAL,NOTSET}
                        Level of verbosity for std.err logger.

  -m MEDIAN_COVERAGE, --median_coverage MEDIAN_COVERAGE
                        Genome median coverage to use instead of estimated value. Non-positive values are ignored.

  -r, --report_solutions
                        Generate report with all solutions.

## Input files format

### The input file

The input file with read counts, _-i_, is expected to contain five columns:
* chrom: chromosome name
* position: genomic position
* reference_count: count of reads with reference 
* alternative_count: count of reads with non-reference 
* Type: Type of non-referencness. Only SNP are used.

The exact names of the columns can be specified in the config file, in the [InputColumns] section.


Besides the above, script expects two more files with genomic data: cyto-bands and list of SuperGood markers, unless it is specified not to filter (_-f False_).

{ASSEMBLY} is as specified with _-a_ parameter.

### Cyto-band file

Name of the file is as follows {ASSEMBLY}_cytoBand.dat. File is expected to contain five, tab delimited, columns:
* '#chrom': name of the chromosome
* chromStart: start position
* chromEnd: end position
* name: name of the cyto band; for example p36.33
* gieStain: intensity of the band, 'acen' is for centromere.

### SuperGood markers file

Name of the file is as follows {ASSEMBLY}_cytoBand.dat. File is expected to contain two, tab delimited, columns: 
* chromosome name
* genomic position

The names of those files can be altered by editing configuration file, the [Input] section.

## Output files

Script can output 5 files: found CNA segments, processed data, detailed log, runs and all considered solutions (refer to ... for detailed explanation).

### CNA segments _{sample_name}.bed_

Found CNA segments are reported in a format of BED file, with 7 columns. First three describe genomic range (chromosome, start, end). Estimated coverage is reported in 4th column. If segment fits any of considered models, last three columns contain model {cn1, cn3, cnL}, clonality (0,1), and score. Score greater than 10 suggests strong possibility of non-heterozygosity in a given region.

###  Processed data _{sample_name}.dat_

File contains input count data, filtered through SG markers list, unless specified otherwise, with 3 additional columns: coverage, vaf and assigned symbol E, N, or U. Useful for papardelle plot.

### Detailed log _{sample_name}.log_

Contents of this file is self-explanatory. 

### Runs _{sample_name}.run_

File contain found runs of symbols (N,U, or E) together with number of found solutions and segments. Intended as an aid in more in-depth analysis of complex cases.

### Solutions _{sample_name}.solutions_

File reports all found solutions for each run. Intended as an aid in more in-depth analysis of complex cases.



![image](https://user-images.githubusercontent.com/103218699/169573241-6c17f36c-9e7c-43fe-99df-1d435996013b.png)
 