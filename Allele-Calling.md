
The allele calling feature in Taranis allows to identify the allele number defined in the cgMLST schema, for each sample FASTA file.

Based on this checking the core gene can be classified in any of the following possibilities:
* Exact Match
* ASM
* ALM
*
* INF
* LNF
* NIPH
* PLOT


The figure below describe the algorithm used to classify each gene from the cgMSLT schema.

<img alt="taranis_diagram_identify_alleles.jpg" src="assets/taranis_diagram_identify_alleles.jpg" width="80%" height="" >


The workflow starts by creating a local blast database for each of the samples.

Then we get the first gene in the cgMLST schema and we are performing a blast using the local database for the first sample file.

We are setting for this blast query with a 100% of identity and with a 100% alignment.

Imagine that as a result of this query, we found that there is a match. In this case we are going to investigate more deeply to find out if in the sample this gene is repeated in the sequence. If yes then we are going to mark this match as **NIPHEM**.

If we only found one match (remember this match was with 100% identity and 100% alignment), could be that we could get more matches when decreasing the identity. So we repeat the query but this time with 90% identity and 100% alignment.

If we get that two or more gene sequence is repeated in the sample we will mark this gene as **NIPH**.

If on contrary only one match is found then we mark this gene as **Exact Match** and we will add the allele number that match in the core gene schema.
 
