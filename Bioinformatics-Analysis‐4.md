#  Multi-Locus Sequence Typing
MLST is a molecular biology technique used in microbiology and genetics to identify and classify microorganisms. It involves comparing the genotypes of multiple loci (genetic regions) within a population or among different populations.
> We used the tool mlst to classify our sequences. 
>To install the tool we used the commands `conda install -c bioconda mlst mlst` `conda activate mlst` and `conda list mlst`.

>>To run mlst we used a for-loop in a script called secondmlstscript.sh but first we used the commands `mv contigs.fa contigs002.fa` and            
  `cp contigs002.fa /home/karencherono/Bioinformatics-miniproject/contigs` to rename or contigs in order to uniquely identify them and then copied 
  them to one directory to easily manipulate them. 

>> The secondmlstscript i.e

>> `#!/bin/bash`

 `#created_by_Karen_and_Dennis`

 `#05_12_23`

 `#alternativemlst_script`

 `#bin/bash`

 `cd ./`

 `cd contigs`

 `for a in *.fa`

 `do`

 `mlst $a -q | cut -f1,2,3 >> mlstresults.tsv`

 `echo completed screening`

 `done`

> ## mlst results

   |contigs |         sequence ID |  strain type ID|
   |---------|--------------------|-----------------|
   |contigs000.fa|   ecoli_achtman_4| -|
   |contigs001.fa |  ecoli_achtman_4 |-|
  | contigs002.fa|   senterica_achtman_2 |    -|
   |contigs998.fa |  ecoli_achtman_4| -|
   |contigs999.fa |  senterica_achtman_2|-|


 |Contigs| sequence ID|Strain type ID|
 |--------|-----------------|---------|
 |contigs77.fa|	ecoli_achtman_4|	131|
 |contigs78.fa|	ecoli_achtman_4|	131|
 |contigs79.fa|	ecoli_achtman_4|	131|
 |contigs80.fa|	ecoli_achtman_4|131|
 |contigs81.fa|	ecoli_achtman_4	|131|
 |contigs82.fa|	ecoli_achtman_4|	131|
 |contigs83.fa|	ecoli_achtman_4|	131|
 |contigs84.fa|	ecoli_achtman_4	|131|
 |contigs85.fa|	ecoli_achtman_4	|131|
 |contigs86.fa|	ecoli_achtman_4	|131|
