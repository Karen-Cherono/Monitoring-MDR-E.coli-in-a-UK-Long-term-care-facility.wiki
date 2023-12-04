# Splitting the sequences
>Illumina sequencers generate two types of sequencing reads: single-read and paired-end sequencing. Single-read sequencing involves sequencing DNA fragments from one end only, while paired-end sequencing sequences both ends of a DNA fragment. Paired-end sequencing is particularly useful for easier analysis of rearrangements, novel transcripts, and more. The paper used paired-end sequencing.

>To split the sequences into forward and reverse reads we used a for-loop in a script called splitscript.sh i.e

`#!/bin/bash`

`#created_by_Karen_and_Dennis`

`#03_12_23`

`#splitting_illumina_reads`

`#bin/bash`

`cd ./`

`for s in ERR775998 ERR775999 ERR776000 ERR776001 ERR776002`

`do`

`cd $s`

`fasterq-dump *.sra`

`cd ../`

`echo completed splitting`

`done`

> These were the results;

 |Downloaded file|  R1               |    R2                |Other file    |
 |---------------|-------------------|----------------------|--------------|                                  
 |ERR775998.sra  |  ERR775998_1.fastq|    ERR775998_2.fastq |   NC_000913.2|
 |ERR775999.sra  | ERR775999_1.fastq |    ERR775999_2.fastq |   NC_000913.2|
 |ERR776000.sra  |  ERR776000_1.fastq|    ERR776000_2.fastq |   NC_000913.2|
 |ERR776001.sra  | ERR776001_1.fastq |   ERR776001_2.fastq  |   NC_000913.2|
 |ERR776002.sra  | ERR776002_1.fastq |   ERR776002_2.fastq  |   NC_000913.2|