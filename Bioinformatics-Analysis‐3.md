# Genome assembly and quality check
>Genome assembly reconstructs a full DNA sequence from short DNA fragments (reads), aligning and merging them to recreate the original genome which is crucial for genome understanding, gene identification, and species evolution.
>For assembly we used the tool **velvet** which is  a bioinformatics tool designed for de novo genome assembly and short-read sequencing alignments. It manipulates de Bruijn graphs for genomic sequence assembly by removing errors and simplifying repeated regions. The tool is capable of forming long contigs from paired-end short reads, with an N50 of in excess of 150kb.

>>To install the tool we used these commands; `conda create -n velvet` `conda activate velvet` `conda install -c bioconda velvet` `conda install -c bioconda perl-velvetoptimiser` and `conda list`.

>>To assemble our reads we used a for-loop in a script called assemblyscript.sh i.e

`#!/bin/bash`

`#created_by_Karen_and_Dennis`

`#03_12_23`

`#assembly-velvet_assembler_optimiser`

`#bin/bash`

`cd ./`

`for s in ERR775998 ERR775999 ERR776000 ERR776001 ERR776002`

`do`

`cd $s`

`velveth assembled_data 31 -shortPaired -fastq *_1.fastq *_2.fastq`

`velvetg assembled_data -min_contig_lgth 200`

`cd ../`

`echo completed assembly`

`done`

>These were the results

 `cd ERR775998`, 

 ERR775998.sra 

 ERR775998_1.fastq 
 
 ERR775998_2.fastq
 
 NC_000913.2 
 
 assembled_data

`cd assembled_data/`,

 Graph 
 LastGraph 

 Log 

 PreGraph
  
 Roadmaps 
 
 Sequences 

 contigs.fa 

 stats.txt

