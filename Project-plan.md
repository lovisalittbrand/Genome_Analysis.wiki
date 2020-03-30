## 1. Introduction
The phenomenon referred to as "dead zones" have increased in number and size over the past years. These zones are marine regions with low dissolved oxygen concentrations (DO). One commonly known dead zone is the northern Gulf of Mexico (nGOM). This region have evolved due to eutrophication of bacterioplankton respiration and seasonal stratification. Due to the large amount of microbes, their respiration have reduced the surrounding oxygen levels so that the environment is not habitable for many organisms. As a result, this will prevent deoxygenation of bottom waters. This condition, where DO is below 2 mgliter^-1/~62.5 mikromol kg^-1, is called hypoxia. The nGOM is one of the largest hypoxic zones in the world, due to the massive nitrogen runoff from Mississippi and Atchafalaya Rivers close by. The nitrogen is absorbed by plankton living at the upper part of the water, which thereafter produce organic matter that will sink and fuel the microbes present at the bottom. As this area continues to expand, its impact on the surrounding ecosystem is growing. It is therefore of interest to get more understanding of the composition and interplay between organisms living in these areas, by identifying their metabolic roles. A previous study conducted by Cameron Thrash _et al._ (2017) had a goal to determine the metabolic roles of uncultivated bacterioplankton lineages in the nGOM. With metagenomic data they assembled genomes of bacteria and concluded that the most abundant groups were Marine Group II Euryarchaeota (MGII), SAR406 and SAR202. Additionally, metatranscriptomic data was used to assess their metabolic activity.

## 2. Goal
The aim with this project is to replicate the analyses made by Cameron Thrash _et al._ (2017) in their paper _Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico ”dead zone”_. This includes studying biological samples coming from the nGOM and to determine what organisms are present in these areas through metagenomic analyses. Furthermore, it is of interest to analyze the expression level of the produced bins, as well as to functionally annotate them and conclude their phylogenetic position. The authors used a dataset too large given the space capacity and time constraint on this project, and a subset of data will therefore be used for these analyses.

## 3. Questions
- What organisms can be identified in the bins produced by the metagenomic analyses?
- What is the metabolic roles (function) of the detected organisms? 
- How does the expression level of bins vary? 
- Are the interpretations from this study similar to those that the authors made? Are the organisms found the same even though this project is based on a subset of their data?

## 4. Data management
### 4.1 Biological and sequence data
The data used for this study consists of microbial samples taken from the oxygen minimum at the bottom of nGOM. The samples had varying DO concentrations (~2.2 to 132 mikromol kg-1). Both DNA and RNA were extracted from the samples and separately sequenced using Illumina HiSeq 2000 which generated 100 bp, pair-end reads. The DNA data used will already be trimmed, but the RNA data has to be trimmed in this project. As Illumina was the sequencing technology used, I will expect to receive short reads. Lastly, the reads will thereafter be used in the metagenomic and metatranscriptomic analyses in this project. 

### 4.2 Data structure
I will try to keep organized files with a clear structure of data, by for example creating tables using Excel. Additionally, I will try to be consistent when naming files in an informative way, and when deciding where to store them. I will have my raw data, modified data and code separated into different folders. I found it of importance to keep the original data if I for some reason have to redo the analyses. Depending on the size of the data, the files that are not too large will be stored in Git to keep as much as possible in the same place. Also, since my space on UPPMAX is limited to 32 Gb, I will compress the files that are big (FASTQ). Below is a summary of all the folders I will create in my repository. I want each code-file to start with a number followed by an informative name. In the overview below examples such as 0_script1 are given. However, I will not actually name them _script1_ but give them a more informative name instead. However, it is hard to give the exact names before starting the project.

![Data management plan](https://github.com/lovisalittbrand/Genome_Analysis/blob/master/Project_documents/Project_plan_images/folder_structure.png)

## 5. Methods
A summary of all planned analyses is found below. However, the number of analyses and softwares chosen might change during the course of the project. An overview of the flow of data and analyses used can be found in Figure 1 below.  

_Figure 1: Flow of data_

### 5.1 Reads Quality Control
Since the whole study will be based on the metagenome assembly, this becomes a critical step. To minimize the possibility of making erroneous interpretations of the final result, it is therefore of much importance to check the reads before assembling. Including bad quality reads in the assembly will result in an assembly of poor quality. The DNA reads will already be trimmed, but it is however still important to assess the quality of those. The software used for the quality control will be **FastQC**, which can be run through UPPMAX. The input to the software will be FASTQ-files containing the reads. The result will be reported in an HTML-file from which I will be able to conclude the quality, which could be of importance to keep in mind further analyses.

### 5.2 Metagenome assembly
The assembly will be conducted using the software **Megahit** as it is optimized for NGS reads (Illumina is a Next Generation Sequencing technology). The outcome of this analyses will be contigs, constructed with contiguous, overlapping reads. 

### 5.3 Assembly evaluation
It is often needed to assess the quality of the resulting contigs from the assembly. Quast will be used as a software for this step, which will accept our reads in FASTQ format. As we are dealing with metagenomes, a variant of the software called **MetaQuast** will be used.  From the analysis we will receive valuable plots and report summaries containing metrics that will help me evaluating the quality of the assembly.

**reference genome?**

### 5.4 Binning
As we have assembled genomes coming from a mix of organisms, it is often useful to get a better overview by structuring them. This is done by diving them into bins depending on a certain set of parameters. In the end, each bin will ideally correspond to a taxonomic group such as a species. By classifying contigs into organisms it will be easier to reconstruct their genome. The software used for metagenome binning will be **MetaBAT**. 

### 5.5 Binning evaluation
After classifying contigs into bins it is of importance to assess the quality of the bins, to determine the performance of the software used. Also, analyzing the properties of the bins (size, GC-content, number of organisms) will provide knowledge that could be useful when drawing final conclusions. The software **CheckM** includes tools that will help to determine the quality, and which will provide me with estimates of taxonomic assignment, completeness and contamination of genes. A part from running CheckM for binning evaluation, I will also use **MetaQuast** for this task. The software will provide me with additional valuable information about the binning such as N50 and assembly lengths.

### 5.6 Functional annotation
Functional annotation, mapping biological information to parts of the metagenome, is important to be able to determine the metabolic roles of organisms. This could give us information about the biochemical function and processes that the microbes are involved in. I will be using the software pipeline **Prokka** for this task, which uses a set of tools to do structural and functional annotation.

### 5.7 Analysis of activity
Analysis of the activity of different parts of the genomes is divided into 3 steps: Mapping, Counting and Expression analyses.

The purpose of mapping is to align reads against a reference and to account for genes having different expression levels. **BWA** is used for this study as we expect that I will mostly have bacterial genomes, which lacks introns (unwanted in BWA). The RNA reads is mapped to a reference and thereafter counted. It is the counting that will give us an estimate of the level of expression. More reads mapped to a specific genomic component, such as a gene, means that it is more expressed and thereby more "active". **Htseq** is a python package that will be used for the counting. Ideally, I would have used the DESeq2 R package to determine whether the expression level of genes vary significantly between the samples of varying DO concentration. This would give me indications whether the oxygen level might have an impact on the metabolism of organisms. However, as I will only receive one sample per concentration level, it will work to run DESeq2 as we can't get any statistics out of one sample. I will therefore try to make some comparisons between the sites with the data from Htseq, which could give me information about genes that are highly expressed in some samples. By using information from step 5.6 I could hopefully make some biological interpretations of the differences in expression.

### 5.8 Phylogenetic placement 
Since the samples for this project probably contain a massive diversity of microorganisms, it could be useful to do a phylogenetic placement of the bins. This will give us understanding of the evolutionary relationship of organisms. **PhyloPhlAn** will be used, which outputs a Newick tree file and a PhyloXML file. The software also includes the tree visualization software **GraPhlAn**, which will be used to visualize the output tree.


## 6. Time plan 
### 6.1 Running time analyses
Below is a summary of the expected running time of most analyses:
* FastQC: ~ 15 min
* Megahit: ~ 6 h (2 cores)
* Quast: ~ 45 min (2 cores) - will be run in two steps (5.3 and 5.5)
* Metabat: < 30 min (2 cores)
* CheckM: ~ 2 h (2 cores)
* Prokka: ~ 1 h (2 cores)
* PhyloPhlAn: ~ 6 h (2 cores)
* BWA: ~ 4-6 h (2 cores)
* Htseq?
* Deseq2: No estimated time

All analyses will be run through UPPMAX, except Quast that will be run locally. Some softwares such as Deseq2 and Prokka have the ability to be run both locally or using UPPMAX. The plan is to practice using UPPMAX for as many softwares as possible, but that might change during the project. I would say that one time bottleneck is the assembly since it is a crucial step of the project as well as one of the more time demanding analyses. Additionally, the first step (quality control of reads) will also probably require longer time. As it is the first analysis I will probably have to spend a lot of time first figuring out how to start writing a script, collecting the correct data, connecting to UPPMAX and the right software. Since I have limited knowledge of performing these types of analysis and using UPPMAX before, I would have to start with gaining some understanding of how everything is connected.

### 6.2 Deadlines 
To make sure that I continuously make progress in the project I plan to follow some deadlines and milestones. Some analyses and the corresponding date when they should be finished are listed below. The time frame for the project is within the time of the course, which ends at 4/6.

* 30/3: Project plan
* 17/4: Assembly (including quality control of reads) _(5.1 and 5.2)_
* 23/4: Binning (including assembly evalution) _(5.3 and 5.4)_
* 29/4: Bin quality control and functional annotation _(5.5 and 5.6)_
* 5/5: RNA mapping _(5.7)_
* 8/5: Phylogeny _(5.8)_
* 28/5: Presentation and report