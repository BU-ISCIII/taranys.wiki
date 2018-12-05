The matching contig file shows the information about the match result from the core gene and the sample.

The file name is called matching_contigs.tsv.

Inside of this file will have the information for all the samples and every core gene.
It is a tabulate separated file with this heading.

Sample Name | Contig | Core Gene | Start | Stop | Direction | Codification
----------- | ------ | --------- | ----- | ---- | --------- | -----------:

**Sample Name** is the name of the sample file.

**Contig** is the number of the contig sample.

**Core Gene** is the name of the gene in the Schema.

**Start** is the position number, inside the contig, where the gene starts in the sample.

**Stop** is the position number, inside the contig, where the gene stops in the sample.

**Direction** shows the sequence direction in the sample. The sign **+** means that it is in forward direction , if value is **-** means it is on reverse.

**Codification** shows the code result of the matching. The possible values can be:

* EXACT when it is an exact match was found.
* INF
* ALM_DELETE
* ALM_INSERT
* ASM_DELETE
* ASM_INSERT
* PLOT
* ERROR

