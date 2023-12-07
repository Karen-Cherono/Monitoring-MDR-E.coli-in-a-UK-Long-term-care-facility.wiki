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

## Results

   |contigs000.fa  |contigs001.fa  |contigs002.fa  |contigs998.fa | contigs999.fa|
   |---------------|---------------|----------------|--------------|-------------|
  | dfrA17 +          |sul 1  -      | sul 1 +     |   blaCTX-M 15 +|    dfrA17 + |      
  | aadA5            | dfrA17 -      | dfrA17+      |  aac(6')-ib-cr + |  mph(A) +|
  | catB3 +          | mph(A) -      | aadA5 +      |  catB3 - |         catB3 -|        
  | tet(A)-           |qacEdeltal -   | blaOXA-1b -  |    dfrA17 -|         blaOXA-1 -|         
   |sul1 -           | aadA5 +        | qacE +       | qacE  + |          tet(A)+|
  | qacEdeltal -     | blaCTX-M 15 -  |              |          |          qacE +|
  | aac(6')-ib-cr5 - | aac(6')-ib-cr - |             |           |         sul 1 +|
  | blaOXA-1 +       | catB3  +        |             |           |                |                                                                




# abritAMR

> abritAMR is a pipeline for the characterisation and reporting of AMR determinants from bacterial sequences, adapting the AMRFinderPlus tool and database for use in clinical and public health microbiology.
>To install this tool we used the commands; `conda create -n abritamr`, `conda env list`, `conda install -c bionda abritamr` and `conda list`.
> > To run we used a script named miniprojectabritamr.sh i.e

`#!/bin/bash`

`#created_by_Dennis_and_Karen`

`#06_12_23`

`#amrscreening_script`

`#bin/bash`

`cd ./`

`for a in ERR775973 ERR775974 ERR775975 ERR775976 ERR776020`

`do`

`cd $a`

`cd assembled_data`

`for b in *contigs.fa`

`do`

`abritamr run -c $b >> amrresults.tsv`

`cd ../`

`cd ../`

`echo completed screening`

`done`



# Results
Virulence genes 

|contigs 01.fa         |contigs 02.fa              |contigs 03.fa              | contigs 04.fa                       | contigs 05.fa               |
|----------------------|---------------------------|---------------------------|-------------------------------------|------------------------------|
|Metal eg  arsC        |Virulence eg  iss,iucB,ybtP|Virulence eg iha,nfaE,papA |Virulence eg  iha,iucB,iucD,nfaE,ybtQ |Virulence eg iucC,iucD,nfaE,papA,ybtQ
|Biocide eg emrE,qacE  |Biocide eg emrE            |Biocide eg emrE,qacE       |Biocide eg emrE,qacEdelta1 asr,ymgB   | Biocide eg  emrE                  
|Virulence eg iucB,ybtP|Metal eg arsC,fieF         |Metal eg arsC,fieF         |Metal eg arsC,fieF                    |Metal eg arsC,fieF                
|Acid eg  asr,ymgB    |Acid eg asr,ymgB            |Acid eg asr,ymgB           |Acid eg asr,ymgB                      |Acid eg asr