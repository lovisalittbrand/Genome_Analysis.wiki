## Introduction
The assembly of the trimmed DNA reads will be done in order to be able to do further analyses. The outcome of this analyses will be contigs, constructed with contiguous, overlapping reads. The goal of an assembly is to reconstruct the original genomes present in the sample. It is crucial to assess the quality of the assembly before moving on with the binning of contains. 

It is often needed to assess the quality of the resulting contigs from the assembly. Quast will be used as a software for this step, which will accept our reads in FASTQ format. As we are dealing with metagenomes, a variant of the software called MetaQuast will be used. The contigs produced will be compared against reference sequences. From the analysis we will receive valuable plots and report summaries containing metrics that will help me evaluating the quality of the assembly.

## Method
For the metagenome assembly the software megahit was used, as it is designed for assemblies of metagenomes. Megahit was run for the genomes collected from sites D1 (_SRR4342129_) and D3 (_SRR4342133_) separately, and the samples were not pooled in during the run. Also, Megahit will perform the assembly multiple times using different sizes of the k-mers. The following parameters were specified when running the analyses:
* -t 2: Specifying the number of threads that will be used in the run
* --kmin-1pass: Necessary command in order to reduce memory usage on UPPMAX
* --k-min 65: Minimum k-mer size that will be tried
* --k-max 105: Maximum k-mer size that will be tried
* --k-step 10: How much the size of k-mer will increase in each iteration
Also, the trimmed DNA reads are given as input and a output directory is specified. As shown in the parameters, the sizes of k-mers tried was therefore 65, 75, 85, 95 and 105 bp. 

The software used for analyzing the quality of the assembly was Metaquast. The output of the run will be a report containing valuable statistics and plots that can be used to assess the quality. The parameter used in the run was:
* t -2: Specifying the number of threads that will be used in the run
Additional input was the final contigs from the assembly, the original trimmed DNA reads and specifying an output directory. 

## Result
The metagenome assembly resulted in 159,944 contigs from site D1 (118,996,402 bp in total) and 160,004 contigs from site D3 (143,197,651 bp in total). However, this result differs from the one that Thrash et al. received when doing the analyses. Their assembly resulted in 28,080 contigs consisting of 217,715,956 bp. This is thus a major difference from the result that I got. One potential reason for this could be explained by that I only had a subset of the total amount of DNA that the authors used. By providing more information to the assembler it may be an easier task building contigs that are of greater length, which thus reduce the number of contigs. This is in contrast to my result, where I got many contigs of shorter length.

MetaQuast provided valuable plots which were used to determine how many contigs from each assembly from the sites were mapped to a reference genome. These plots are shown below in figure 1 and 2.



![Result Site D1](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_images/Assembly/SiteD1.png)

_Figure 1: Result Site D1_


![Result Site D3](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_images/Assembly/SiteD3.png)

_Figure 2: Result Site D3_


It is noticeable that there were not many contigs that were mapped back to a reference genome. This could be explained by that we have samples that may contain many previously uncultivated species. If they have not be cultivated and studied before, they may not exist in the databases that MetaQuast used in its search. Therefore, this result does not necessarily mean that our assembly was of poor quality. A summary of the species that did show a match against our contigs are presented in figure 3 and 4 below. These species are .. As seen by the numbers in these figures, the majority of the contigs were not aligned. 


![Species Site D1](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_images/Assembly/SpeciesD1.png)

_Figure 3: Reference genomes mapped to contigs from Site D1_


![Species Site D3](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_images/Assembly/SpeciesD3.png)

_Figure 4: Reference genomes mapped to contigs from Site D3_