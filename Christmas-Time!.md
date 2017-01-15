# Running Abyss on Uppmax
## ''There is nothing permanent except change, Heraclitus''

Today I started writing the small script to run Abyss:

* 1st attempt
 '' #!/bin/bash -l

##### #SBATCH -A g2016025
##### #SBATCH -p node
##### #SBATCH -n 8
##### #SBATCH -t 1:00:00
##### #SBATCH -J sprucecp_assembly_abyss

module load bioinfo-tools
module load abyss/1.3.7
module load bowtie

abyss-pe k=64 name=spruce lib='reads' reads=' proj/g2016025/Group1/data/z4006c01.g.ipe.1.fq /proj/g2016025/Group1/data/z4006c01.g.ipe.2.fq' ''

My output was:
Primary job  terminated normally, but 1 process returned
a non-zero exit code.. Per user-direction, the job has been aborted.

mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated.

I didn't understand the cause of that problem, so I continued by altering some parts of the script and experimenting!!

* 2nd attempt
'' #!/bin/bash -l

##### #SBATCH -A g2016025
##### #SBATCH -p node
##### #SBATCH -n 8
##### #SBATCH -t 1:00:00
##### #SBATCH -J sprucecp_assembly_abyss_2

module load bioinfo-tools
module load abyss/1.3.7
module load bowtie

abyss-pe k=64 name=spruce_2 in='proj/g2016025/Group1/data/z4006c01.g.ipe.1.fq /proj/g2016025/Group1/data/z4006c01.g.ipe.2.fq'''

The job was cancelled again!

* 3rd version was for k=31: 
 ''#!/bin/bash -l

##### #SBATCH -A g2016025
##### #SBATCH -p node
##### #SBATCH -n 4
##### #SBATCH -t 13:00:00
##### #SBATCH -J sprucecp_assembly_abyss_5

module load gcc openmpi
module add bioinfo-tools abyss/1.9.0

##### #cd /proj/g2016025/Group1/data

###### # Commands
abyss-pe np=$SLURM_NPROCS name=chloro k=31 in='/proj/g2016025/Group1/data/z4006c01.g.ipe.1.fq /proj/g2016025/Group1/data/z4006c01.g.ipe.2.fq'''

The assembler run normally and perfect! I realized that my main problem was the time, since I tried to run for shorter time than it should be! It took around 8 hours!

*Comments:*
- pe: the reads are paired end
- name: name of the output file
- k=31: means that k is 31 in the de Bruijn graph 
- in: the input file which contains the reads


- Output files from Abyss (help from **https://github.com/bcgsc/abyss/wiki/ABySS-File-Formats**) :
  -  name-contigs.fa     Final contigs in Fasta format  
  -  name-contigs.dot    contig overlap graph (Graphviz format)
  -  name-bubbles.fa     Equal-length variant sequences (fasta format)
  -  name-indel.fa       Different-length variant sequences (fasta)   
  -  .dist               Estimates the distance between contigs
  -  .path              Lista of merged contigs 
  -  .hist              Histogram of a library
  -  coverage.hist      K-mer coverage in histogram
  -  -stats             Statistics(e.g. N50) for the unitigs, contigs, scaffolds
