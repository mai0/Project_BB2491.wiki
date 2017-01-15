# 
## ''Since we cannot change reality, let us change the eyes which see reality, Kazantzakis''

Today I will run Abyss with k-64 to check if there are differences in the statistical analysis, compared to k=31.

I run the script below:

''#!/bin/bash -l

##### #SBATCH -A g2016025
##### #SBATCH -p node
##### #SBATCH -n 8
##### #SBATCH -t 13:00:00
##### #SBATCH -J sprucecp_assembly_abyss_64

module load gcc openmpi
module add bioinfo-tools abyss/1.9.0

##### #cd /proj/g2016025/Group1/data


abyss-pe np=$SLURM_NPROCS name=chloro k=64 in='/proj/g2016025/Group1/data/z4006c01.g.ipe.1.fq /proj/g2016025/Group1/data/z4006c01.g.ipe.2.fq'


The output files were: 
Abyss_try4_sbatch.sh  chloro-2.path    chloro-4.fa	chloro-5.path	   chloro-7.dot        chloro-contigs.fa     chloro-stats.tab	 slurm-9568290.out
chloro-1.dot	      chloro-3.dist    chloro-4.fa.fai	chloro-6.dist.dot  chloro-7.fa	       chloro-indel.fa	     chloro-unitigs.fa
chloro-1.fa	      chloro-3.dot     chloro-4.path1	chloro-6.dot	   chloro-7.path       chloro-scaffolds.dot  contig_counts.tsv
chloro-1.path	      chloro-3.fa      chloro-4.path2	chloro-6.fa	   chloro-8.dot        chloro-scaffolds.fa   conting_counts.tsv
chloro-2.dot	      chloro-3.fa.fai  chloro-4.path3	chloro-6.hist	   chloro-8.fa	       chloro-stats	     coverage.hist
chloro-2.dot1	      chloro-3.hist    chloro-5.dot	chloro-6.path	   chloro-bubbles.fa   chloro-stats.csv      
chloro-2.fa	      chloro-4.dot     chloro-5.fa	chloro-6.path.dot  chloro-contigs.dot  chloro-stats.md	     slurm-9398346.out

The k=64 seems to be reasonable because the reads are 75 nt and enriched for cpDNA.

* The statistics are:

where it seems that the N50 is much better for k=64 than for k=31. We are looking mostly on the scaffolds because the scaffolds are kind complete structure for the assembly and they are going to be used in the gene annotation! The N50 = 2136 seems good since is close to the gene size, since the sum of the bases is 620229. I would expect though that the E size should be higher but it is still good. 


* My next steps were to optimize the k!
I looked on the documentation and I run a script:

##### ''#!/bin/bash -l

##### #SBATCH -A g2016025
##### #SBATCH -p node
##### #SBATCH -n 4
##### #SBATCH -t 13:00:00
##### #SBATCH -J optimization

module load gcc openmpi
module add bioinfo-tools abyss/1.9.0

export k
for k in {20..40}; do
    mkdir k$k
    abyss-pe -C k$k name=chloro in='/proj/g2016025/Group1/data/z4006c01.g.ipe.1.fq /proj/g2016025/Group1/data/z4006c01.g.ipe.2.fq'
done
abyss-fac k*/chloro-contigs.fa ''


However, I realized that it needed a lot of time running, and unfortunately we didn't have the luxury!

On these days, that Oliver was in Canada and Taner in Sweden, our communication was kinda restricted but we tries to be on the same track!

I discussed several times for the progress of his assembler and mine and we concluded that Abyss performed better for k=64 (regarding the scaffolds). On the other hand SOAP showed for k=63, N50=212 and for k=30 N50=129. 