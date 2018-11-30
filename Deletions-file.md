When looking for the alignment on blast it is possible that the length of the matching was shorter that allele schema. 
This is because some nucleotide are not present on the sample and when blast look for the matching find some deletions in the sample.

The information about this scenario is pop out in a file called deletions.tsv. 
It is a tabulate separated file with this heading.

Core Gene | Sample Name | Deletion item | Allele | Contig | Bitscore
--------- | ----------- | ------------- | ------ | ------ | -------:

Query length | Contig length | New sequence length | Mismatch | gaps
------------ | ------------- | ------------------- | -------- | ---:

Contig start | Contig end | New sequence
------------ | ---------- | -----------:



