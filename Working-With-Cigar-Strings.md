![](https://github.com/BD2KGenomics/ga4gh-integration/blob/master/Cigar-Notations.png)

1- Observe that the first "ALIGNMENT MATCH" (underlined in turquoise), has an operation length of 67 characters. That is, 67 contiguous alleles define that region.

2- The "DELETE" operation (underlined in red), is of length two. You can note, "POS_STRAND" in comparison to the "Reference Base" that two alleles have been deleted, position 68 and 69 from the reference base.

** NOTE ** Thus far, we can conclude/assume that all operations from "CigarUnit" are contiguous.   

3- The second "ALIGNMENT MATCH" is of length 26, (underlined in blue). 

4- The following "INSERT" operation (underlined in orange) of length 1, can be observed in the "POS STRAND" section. It is an allele that is not contained in the "Reference Base" but it is in the read. 

5- Lastly, the last "ALIGNMENT MATCH" of size 6 (underline in green/yellow) which seems correct in comparison to the reference base, also note that the last allele in the "POS STRAND" is not in the reference, because the reference base is of the same size of the read, but if one was to obtain one more allele for the reference base, this allele _'C'_ will be observed. 

Lastly, observe that the underlines in purple could be read quality deviations such as misreads or misalignments, because it seems to be quite a high number for variants. If anyone can expand on those unidentify mismatches, it would be of grate help.  

* Another "Alignment Match" cigar-unit interpretation as well as "CLIP_SOFT"

![](https://github.com/david4096/bioapi-examples/blob/master/python_notebooks/Cigar-Notes%20:%20ClipSoft.png)

Note that alignment match was previously defined and observe, but the image observes them in bright pink. 

6- "CLIP SOFT" is a rather complex interpretation, that I am unable to fully define. But according to a definition obtained in [http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-S14-S7], says "soft-clipped sequence is an unmatched fragment in a partially mapped read." Which indicates that the majority of the read is detected and mapped, but certain regions must be discarded due to large inaccuracies.
In the image, we have three different reads, with the clip-soft operation (in red) with different lengths.    