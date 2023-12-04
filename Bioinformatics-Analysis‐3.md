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

 `cd ERR775998`, ERR775998.sra ERR775998_1.fastq ERR775998_2.fastq NC_000913.2 assembled_data

`cd assembled_data/`,
 Graph  LastGraph Log PreGraph Roadmaps Sequences contigs.fa stats.txt


# Quality check
>QUAST (Quality Assessment Tool for Genome Assemblies) is a software tool designed to assess the quality of genome assemblies it can evaluate assemblies both with and without a reference genome, and it can generate various metrics, including contig size, N50, misassemblies, and gene coverage.

> To install quast we used the commands; `conda create -n quast quast` `conda env list` and `conda list`.

>To run quality check on our assemblies we used a for-loop in a scrip called qualitycheckscript.sh i.e

`#!/bin/bash`

`#created_by_Karen_and_Dennis`

`#04_12_23`

`#qualitycheck_using_quast`

`#bin/bash`

`cd ./`

`for a in ERR775998 ERR775999 ERR776000 ERR776001 ERR776002`

`do`

`cd $a`

`cd assembled_data`

`python /home/karencherono/miniconda3/envs/quast/bin/quast -o qualitycheck_data contigs.fa`

`cd ../`

`cd ../`

`echo completed quality check`

`done`

>>These were the results:

>> /home/karencherono/Bioinformatics-miniproject/ERR775998/assembled_data/qualitycheck_data

>> report.html

|Statistics without reference|	contigs-1 | contigs-2 | contigs-3|  contigs-4 | contigs-5|
|----------------------------|------------|-----------|----------|------------|----------|
|# contigs	             |  3436      |  3478     |      3480 |      3509 |     3517|
|# contigs (>= 0 bp)	|        7398    |   7537    |    7093     |  6975     | 7439|
|# contigs (>= 1000 bp)	 |       1109   |    1008     |   1157  |     1240   |   1028|
|# contigs (>= 5000 bp)  |	0   |       0    |       0  |        0  |       0|
|# contigs (>= 10000 bp) |	0  |        0    |       0   |       0   |      0|
|# contigs (>= 25000 bp) |	0  |        0      |     0    |      0   |      0|
|# contigs (>= 50000 bp) |	0   |       0     |      0     |     0   |      0|
|Largest contig   	|        4627 |      3955 |       4963 |      4176  |    4408|
|Total length	   |             3227545 |   3164644 |    3348479 |   3438597 |  3234688|
|Total length (>= 0 bp)	    |    4544398 |   4486074 |    4547710 |   4570619 |  4512906|
|Total length (>= 1000 bp)    |   1593531 |   1437842 |    1712300 |   1847011 |  1483856|
|Total length (>= 5000 bp)	|0       |   0      |     0    |      0      |   0|
|Total length (>= 10000 bp)|	0   |       0       |    0    |      0    |     0|
|Total length (>= 25000 bp)|	0   |       0   |        0   |       0    |     0|
|Total length (>= 50000 bp)|	0   |       0   |        0   |       0   |      0|
|N50	                    |    987|        945  |       1018   |    1050   |   949|
|N90	                    |    585 |       580 |        583    |    590  |     578  | 
|auN	                     |   1145.9 |    1103 |       1200.5 |    1229.8 |   1222.6|
|L50	                       | 1130  |     1157  |      1120  |     1116  |    1165|
|L90	                       | 2840  |     2891  |      2858   |    2876  |    2918|
|GC (%)                        |  50.5   |    50.44  |     50.5 |      50.47  |   50.53|
|Mismatches   |                           |           |          |       |        |
|# N's per 100 kbp  |             0  |        0    |       0   |        0  |      0|
|# N's                          | 0    |      0    |       0     |      0    |    0|

