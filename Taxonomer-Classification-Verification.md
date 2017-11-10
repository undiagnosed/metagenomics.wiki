# Optional data quality control
The raw sequencing data delivered from Aperiomics has adapters and primers trimmed and is in a 2x75bp format. For maximum sensitivity, you can put unfiltered data through taxonomer, but you'll have more junk to sort through afterwards. In this case, reads were trimmed with Trimmomatic. From looking at the data with FastQC, there was some significant base bias at the ends of the reads so those bases were trimmed off using the HEADCROP and CROP parameters. Leading and trailing bases with a quality score of less than 20 were trimmed using the LEADING and TRAILING parameters. Sliding window quality filtering was used as well and any reads less than 40bp after trimming were discarded. The command is shown below:

    java -jar trimmomatic-0.36.jar PE 09272017_10095101_R1.fastq.gz 09272017_10095101_R2.fastq.gz 09272017_10095101_R1_trimmed_paired.fastq.gz 09272017_10095101_R1_trimmed_unpaired.fastq.gz 09272017_10095101_R2_trimmed_paired.fastq.gz 09272017_10095101_R2_trimmed_unpaired.fastq.gz HEADCROP:10 CROP:62 LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:40

# Optional subtract human reads
For maximum sensitivity, you can leave human reads in and sort through the results after. However, it is possible to map the reads to human DNA and RNA and then remove those reads so they are not included in the taxonomer analysis. However, this is a fairly involved process and since we want maximum sensitivity here, we'll skip that step and deal with it post-classification.

# Upload data and run taxonomer
The paired-end data must be uploaded to the [Taxonomer](https://www.taxonomer.com) server. I found that specifying URLs for pair-end data did not seem to work. After uploaded and the quick analysis is done, perform a full analysis.

# Download raw taxonomer classification file
After running a full analysis on [Taxonomer](https://www.taxonomer.com), navigate to the results menu in the top right corner and select "Raw Taxonomer Results".

![Taxonomer](https://i.imgur.com/ZCedY35.png)

# Download taxonomy IDs for organism(s) of interest

For virus this corresponds to NCBI taxid. For bacteria, this corresponds to an artificial ID to the greengenes database, likewise for fungi except to the UNITE database. For Human this is an artificial ID to a gene. According to the [Taxonomer paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4880956/), the greengenes 3.8 99% OTUs are used for bacteria classification. However, the taxids in the raw taxonomer output don't all map to the greengenes database and I'm not sure how to translate the numbers. Therefore, this example will demonstrate the procedure for a virus using the NCBI taxonomy database which is more straightforward.

In this case, we'll look at retrovirus classifications made by taxonomer. The sunburst plot is shown below:

![Retroviruses](https://i.imgur.com/USwnQ5s.png)

In this case there are only a few reads to look at. There is 1 read for HERV W (not labeled on plot), 1 read for HIV-1, and 5 reads for FeLV.

Navigate to the [NCBI Taxonomy website](https://www.ncbi.nlm.nih.gov/taxonomy). Search for the organism of interest in the taxonomy search bar at the top of the page. Click on the target organism name, in this case we'll look up Feline Leukemia Virus. You should see the page shown below:

![Taxonomy](https://i.imgur.com/1D3VR8R.png)

Click in the Taxonomy subtree links in the Entrez records table on the right side of the page. This will enter the query "txid11768[Subtree]" in the search bar at the top of the page and give you a listing of results. 

Click the send to link and select file, then from the drop down menu select taxid list as shown below. Click the create file button to download the text file of taxids.

![Taxids](https://i.imgur.com/vfwIrMT.png)

# Download and run python filter program

For this step you will need to have python installed on your computer as well as biopython. Once you have those installed, download the filtering program.

TODO...



