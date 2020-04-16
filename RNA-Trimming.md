## Introduction
Since the RNA reads I was given in the project was not trimmed, it was necessary to do this step manually in order to increase the quality of the reads. The trimming will remove for example adapters that remain from the Illumina sequencing, which would otherwise interfere with the downstream analyses.

## Method
The trimming was done using the software Trimmomatic which were run on UPPMAX. Two different runs of trimming were performed with variations in the parameters used. The parameters used in both runs of Trimmomatic were:
* PE: Specifying that we want to use the paired-end mode of the software as we have paired-end reads of RNA 
* -threads 2: Specifying number of threads I want to use in the run
* -phred33: Specifying that we want to use the Phred-33 quality score which is also used in the original paper.
* The untrimmed RNA reads were included in the command as well as specification of names of the output files

The different trimming steps used for both runs were:
* ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10: This step will cut the adapter and other possible Illumina sequences from the read. The file path leads to a directory containing Illumina adapters that the reads will be compared against. This step leads to a trade-off of preserving sensitivity (removing contaminants) and specificity (keeping all non-contaminants). The second parameter specified after ILLUMINACLIP, 2, corresponds to the number of seedMismatches which is the maximum mismatch count which will still be regarded as a full match. The third parameter, 30, represents the palindromeClipThreshold which corresponds to **????????????**
The fourth parameter, 10 corresponds to simpleClipThreshold which explains how accurate the match between an adapter must be to a read. 
* LEADING: 3: This step remove the bases in the start of the read in case they are below a quality threshold of 3
* TRAILING: 3: This step remove the bases in the end of the read in case they are below a quality threshold of 3.
* MINLEN: 50: This step will remove the read if it is shorter than 50 bp. 

In between the runs of trimming the quality of the trimmed reads were analyzed with FastQC. The result from this quality check is presented in the next section. As the quality was still not optimal, a second attempt of trimming was performed with an additional parameter _SLIDINGWINDOW_:
* SLIDINGWINDOW:4:30: This step will perform a sliding window trimming procedure. 4 correspond to the window size and 30 to the required quality of the window. For each window it calculates the average quality and checks whether it is below the required quality score-threshold. It will make a cut in case the it is. This will result in high quality bases not being removed only due to one adjacent poor quality base. 


http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf


## Result
The result from running Trimmomatic is FASTQ-files containing the trimmed reads (both paired and unpaired versions). We are only interested in the paired reads. The result from running FastQC on the trimmed reads showed that the quality had improved after trimming. Figure 1 shows how metrics differed for the read-file _SRR4342137.2_ after trimming.When comparing the FastQC-reports from before trimming and the first trimming many metrics that were previously red were now orange och green marked. Especially the _Adapter content_ for the reads did now show very low signals of the universal Illumina adapter, which is displayed in figure 2. The overrepresented sequences did also decrease much. However, many metrics were still marked in most read-files such as _Per Tile Sequence Quality_ and _Sequence Duplication levels_. The Per Tile Sequence Quality is displayed in figure 3 below. **What does these mean????**

![Statistics after trimming](https://github.com/lovisalittbrand/Genome_Analysis/tree/master/Project_documents/Project_images/RNATrimming/Trimming1.png)
_Figure 1: This figure shows how the statistics were marked before (left) and after (right) trimming._

![Adapter Content after trimming](https://github.com/lovisalittbrand/Genome_Analysis/tree/master/Project_documents/Project_images/RNATrimming/Trimming2.png)
_Figure 2: Adapter content after trimming._

![Per Tile Sequence Quality after trimming](https://github.com/lovisalittbrand/Genome_Analysis/tree/master/Project_documents/Project_images/RNATrimming/Trimming3.png)
_Figure 3: Per Tile Sequence Quality after trimming._

I made a second attempt of trimming where I included the SLIDINGWINDOW-step. When analyzing the new reports from FastQC it again showed an improvement in quality. Figure 4 below shows how the markings of the same read-file changed when including that parameter in the trimming. Figure 5 shows how the _Per Tile sequence Quality_ improved.

![Statistics after second attempt of trimming](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_images/RNATrimming/Trimming4.png)

_Figure 4: Statistics after second attempt of trimming._

![Per Tile Sequence Quality after second attempt of trimming](https://github.com/lovisalittbrand/Genome_Analysis/tree/master/Project_documents/Project_images/RNATrimming/Trimming5.png)
_Figure 5: Per Tile Sequence Quality after second attempt of trimming._

