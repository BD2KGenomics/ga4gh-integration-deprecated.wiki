![](https://github.com/BD2KGenomics/ga4gh-integration/blob/master/Cigar-Notations.png)

1- Observe that the first "ALIGNMENT MATCH" (underlined in turquoise), has an operation length of 67 characters. That is, 67 contiguous alleles define that region.

2- The "DELETE" operation (underlined in red), is of length two. You can note, "POS_STRAND" in comparison to the "Reference Base" that two alleles have been deleted, position 68 and 69 from the reference base.

** NOTE ** Thus far, we can conclude/assume that all operations from "CigarUnit" are contiguous.   

3- The second "ALIGNMENT MATCH" is of length 26, (underlined in blue). 

4- The following "INSERT" operation (in orange) of length 1, can be observed in the "POS STRAND"