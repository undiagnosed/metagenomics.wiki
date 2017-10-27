# Analysis

[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) allows you to quickly assess the quality of the sequencing data you're working with. 

![FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc.png)

# Trimming tools

There are many different trimming tools available, all with different strengths and weaknesses. The following example demonstrates usage of the [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) trimmer for paired-end reads.

    java -jar trimmomatic-0.36.jar PE R1.fastq.gz R2.fastq.gz R1_trimmed_paired.fastq.gz R1_trimmed_unpaired.fastq.gz R2_trimmed_paired.fastq.gz R2_trimmed_unpaired.fastq.gz LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:50