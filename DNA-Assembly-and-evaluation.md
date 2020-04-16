## Introduction
The assembly of the trimmed DNA reads will be done in order to be able to do further analyses. The outcome of this analyses will be contigs, constructed with contiguous, overlapping reads. It is crucial to assess the quality of the assembly before moving on with the binning of contains. 

It is often needed to assess the quality of the resulting contigs from the assembly. Quast will be used as a software for this step, which will accept our reads in FASTQ format. As we are dealing with metagenomes, a variant of the software called MetaQuast will be used. From the analysis we will receive valuable plots and report summaries containing metrics that will help me evaluating the quality of the assembly.

## Method
For the metagenome assembly the software megahit was used. Megahit works.. The following parameters were specified when running the analyses:
* -t 2: Specifying the number of threads that will be used in the run
* --kmin-1pass: Necessary command in order to reduce memory usage on UPPMAX
* --k-min 65: Minimum k-mer size that will be tried
* --k-max 105: Maximum k-mer size that will be tried
* --k-step 10: How much the size of k-mer will increase in each iteration
Also, the trimmed DNA reads are given as input and a output directory is specified. 




## Result