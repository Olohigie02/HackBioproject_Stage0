‎# to print my name
‎1. echo 'Osioria_Favour'
‎ 
‎ # to create folder titled name
‎2. mkdir Osioria_Favour
‎
‎ # to create new folder ‘biocomputing’
‎3. mkdir biocomputing
‎ 
‎# to change to the new folder with a single command
‎cd biocomputing
‎
‎# to download files
‎4. wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.fna 
‎wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.gbk
‎wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.gbk
‎
‎# to move file to folder
‎5. mv wildtype.fna Osioria_Favour
‎
‎ # to remove duplicate file
‎6. rm wildtype.gbk.1
‎
‎ # to scan file to confirm if mutant
‎7. grep ‘tatatata’ wildtype.fna
‎ 
‎ # to print all matching line into a new file
‎8. grep ‘tatatata’ wildtype.fna > mutant_file.txt 
‎
‎# to count number of lines excluding header in .gbk file
‎9. tail –n  +2 wildtype.gbk.1 | wc -l
‎
‎# to print the sequence length of the .gbk file
‎10. awk ‘/LOCUS/ {print $3}’ wildtype.gbk
‎
‎# to print source organism of .gbk file
‎11. grep ‘^SOURCE’ wildtype.gbk | head –l
‎
‎# to list gene names of .gbk file
‎12. grep ‘/gene=’ wildtype.gbk
‎
‎# to clear terminal space 
‎13. clear
‎
‎ # to print all command used
‎history > history.txt
‎
‎# to list files in folders
‎14. ls
‎cd ../
‎ls 
‎
‎
‎
‎Project 2
‎
‎# to activate base conda environment
‎wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
‎bash Miniconda3-latest-Linux-x86_64.sh
‎
‎# to configure channels for bioinformatics
‎conda config --add channels defaults
‎conda config --add channels bioconda
‎conda config --add channels conda-forge
‎
‎# to create conda environment 
‎conda create -n funtools python=3.10
‎
‎# to activate funtools environment
‎conda activate funtools
‎
‎# to install figlet
‎sudo  apt install figlet
‎
‎#to run figlet
‎figlet ‘Osioria_Favour'
‎
‎#to deactivate funtools 
‎conda deactivate
‎
‎# to install bwa through biconda channel
‎conda install bwa
‎
‎# to install blast through biconda channel
‎conda install blast
‎
‎# to install samtools through biconda channel
‎conda install samtools
‎
‎# to install bedtools through biconda channel
‎conda install bedtools
‎
‎# to install spades.py through biconda channel
‎conda install spades.py
‎
‎# to install bcftools
‎conda install bcftools
‎
‎# to install fastp
‎conda install fastp
‎
‎# to install multiqc 
‎conda install multiqc
‎
