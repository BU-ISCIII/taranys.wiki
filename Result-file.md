The result file is the main file that shows the matrix result of the allele calling.

The file name is called result.tsv.

Inside of this file will have the matrix information where the rows contains the samples and the columns the core gene in the schema.
It is a tabulate separated file with this heading.

Sample Name | lmo0001 | lmo0002 | ....
----------- | ------- | ------- | ---:

For detailed information about the coding values in the result file see the [Alleld calling description](https://github.com/BU-ISCIII/taranis/wiki/Allele-Calling)

An example of this file .

Sample Name | lmo0001 | lmo0002              | lmo0005 | lmo0023
----------- | ------- | -------------------- | ------- | ------:
RA-L24534   |   134   | ASM_DELETE_lmo0002_0 | LNF     | PLOT 
RA-L26489   |  2      | INF_lmo0002_0        |  75     |  3

This output file can be uploaded into [phyloviz ](https://online.phyloviz.net/index) using the upload data frame option. The application will display the minimun spaning tree.
 
Tutorial of this tool can be found on [phyloviz tutorial](http://www.phyloviz.net/wiki/tutorial/)
 

