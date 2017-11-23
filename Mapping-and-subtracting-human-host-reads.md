# Mapping human reads to determine depletion quality

The following procedure is based on the one described in [Efficient and unbiased
metagenomic recovery of RNA
virus genomes from human plasma
samples](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5482852/). By using the same procedure, we can compare our plasma sample RNA depletion and library preparation quality to that described in the paper.

First, download the [March 2009 GRCh37 release](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/bigZips/chromFa.tar.gz) of the human genome. Next, download the human rRNA sequences: [NR_003286.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_003286.1), [NR_003287.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_003287.1), [V00589.1](https://www.ncbi.nlm.nih.gov/nuccore/V00589.1), [NR_003285.2](https://www.ncbi.nlm.nih.gov/nuccore/NR_003285.2), [gi|251831106:648-1601](https://www.ncbi.nlm.nih.gov/nuccore/NC_012920.1?from=648&to=1601&sat=4&sat_key=126362517&report=fasta), and [gi|251831106:1671-
3229](https://www.ncbi.nlm.nih.gov/nuccore/NC_012920.1?from=1671&to=3229&sat=4&sat_key=126362517&report=fasta).

Concatenate the human genome fasta files into one file and the rRNA files into one file. Examples using cat are shown below.

    cat *.fa > genome.fa
    cat *.fasta > rRNA.fasta

Before mapping, we will trim the reads for quality control. The paper used Trimmomatic-0.30 and trimmed leading and trailing bases with phred scores below 20. Reads shorter than 50 bases were discarded. We'll use Trimmomatic-0.36 as it's the current version and older versions don't seem to be archived. The read lengths in the paper were not specified, but our data is 2x75bp. Limiting to 50bp may be a bit aggressive given the 75bp read length, but we'll use it here. 

Mapping of trimmed paired-end FASTQ to one or more virus reference genomes was also performed using BWA
MEM 0.7.5a. In each case, two independent mappings were performed, using as a reference the viral sequences, sup-
plemented firstly by the March 2009 ‘GRCh37’ release of the human genome, and secondly by a set of human rRNA
sequences (NR_003286.1, NR_003287.1, V00589.1, NR_003285.2, gij251831106:648-1601, and gij251831106:1671-
3229, as per Malboeuf et al. 38 ).

![Example](https://i.imgur.com/ga1f3z4.png)
![Table](https://i.imgur.com/fJU18eX.png)

# Mapping human reads to subtract from data

TODO

[Removing human reads using bowtie2](http://www.metagenomics.wiki/tools/short-read/remove-host-sequences)