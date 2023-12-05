# Antimicrobial resistance genes

>For AMR genes screening we used the tool AMRFinder which is a bioinformatics tool used to identify antimicrobial resistance genes in bacterial 
 genomes. It is developed by the National Center for Biotechnology Information (NCBI) and is available as an open-source tool.

>To install this tool we used the commands; `conda create -n AMRFinder`, `conda env list`, `conda activate AMRFinder`, `conda install -c bioconda AMRFinder`and `conda list`.

>To update AMRFinder we used `amrfinder -U` and `AMRFinder --help` for usage.

>To run we used a script named amrfinderscript.sh i.e

     #!/bin/bash 

     #created_by_Karen_and_Dennis 

     #05_12_23 

     #amrscreening_script 

     #bin/bash 
 
     cd ./ 

     cd contigs 

     for a in *.fa 

     do 

     amrfinder -n $a >> amrresults.tsv 

     echo completed screening 

     done 