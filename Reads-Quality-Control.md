## Introduction
The purpose of doing a quality control on the reads is to minimize making erroneous interpretations when doing the assembly. Since the assembly is based on the reads, their quality might also affect the quality on the assembly. Including bad quality reads in the assembly will therefore result in an assembly of poor quality. 

## Method
The quality check of the reads is done using the software FastQC through UPPMAX. The parameters used when running FastQC are the following:
* -t 2: Specifying the number of threads I want to run 
* -f fastq: Specifying the format of the RNA and DNA reads
* -o ~/analyses/01_preprocessing/reads_QC_DNA or ~/analyses/01_preprocessing/reads_QC_RNA: Specifying the output directory of the result

The files containing the reads are also given as input when calling FastQC. This step is done for both the trimmed DNA reads and the untrimmed RNA reads. Trimming of RNA will be done in a later step, where an additional quality check will also be done to evaluate the result of the trimming. 

## Result
The output of FastQC consists of an HTML-report containing a set of valuable metrics for each file of reads that was given as an input. 

### DNA reads
The quality of all DNA reads were pretty similar. They had good quality (green marking) on all statistics except for _Per sequence GC content_ (red marking) and _Sequence Length Distribution_ (orange marking). When analyzing the plot showing the number of GC counts per read it did not look similar to the theoretical distribution. It is however difficult to conclude what could be the reason for this. 

The _Sequence Length Distribution_

### RNA reads
The quality on the RNA reads were much worse than the DNA reads. The majority of the metrics were had a red or orange marking. On the _Per base sequence quality_ it was possible to see that the quality scores of the reads got much lower as the sequencing of the read progressed. This exceeded to a level that is not acceptable. Another interesting metric to analyze was the _Adapter Content_, where all RNA reads resulted in high signals of the Illumina Universal Adapter. When comparing the result with the DNA reads, they had no signal from either adapter. This is therefore explained by the RNA reads not being trimmed, and this result will probably change as they are trimmed. Additionally, it was possible to see that the RNA reads had a number of overrepresented sequences consisting of both adapters and PCR primers. This is in contrast to the DNA reads, which had no overrepresented sequences as the primers are also removed during the trimming. 