# Download raw taxonomer classification file
After running a full analysis on [Taxonomer](https://www.taxonomer.com), navigate to the results menu in the top right corner and select "Raw Taxonomer Results".

![Taxonomer](https://i.imgur.com/ZCedY35.png)

# Download taxonomy IDs for organism(s) of interest

For virus this corresponds to NCBI taxid. For bacteria, this corresponds to an artificial ID to the greengenes database, likewise for fungi except to the UNITE database. For Human this is an artificial ID to a gene. According to the (Taxonomer paper)[https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4880956/], the greengenes 3.8 99% OTUs are used for bacteria classification. However, the taxids in the raw taxonomer output don't all map to the greengenes database and I'm not sure how to translate the numbers. Therefore, this example will demonstrate the procedure for a virus using the NCBI taxonomy database which is more straightforward.

Navigate to the [NCBI Taxonomy website](https://www.ncbi.nlm.nih.gov/taxonomy). Search for the organism of interest in the taxonomy search bar at the top of the page. 

TODO...
