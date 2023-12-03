# Downloading the sequences
>We used SRA toolkit to download our sequences. First we created an environment for the tool then installed using these commands;
 `conda create -n SRAtoolkit`, `conda activate SRAtoolkit` and ` sudo apt install sra-toolkit`. We then used a for-loop in a script called downloadsscript.sh i.e 

``#!/bin/bash``

``#Created_by_Karen_and_Dennis``

``#03_12_23``

``#Downloading_SRA_sequences``

``#bin/bash``

``for s in ERR775998 ERR775999 ERR776000 ERR776001 ERR776002``

``do``

``prefetch $s``

``echo completed downloading``

``done``

>>To run the script we used the command ` bash downloadscript.sh`.

>>To check the availability of the downloaded sequences we used the command `ls` in the current directory. 

>>These were the results; {(SRAtoolkit) karencherono@DESKTOP-OE8D2M1:~/Bioinformatics-miniproject$ ls

ERR775998    ERR775999   ERR776000   ERR776001   ERR776002   downloadscript.sh}.