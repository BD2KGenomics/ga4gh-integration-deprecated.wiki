1kg directions

# Repository administration

The GA4GH reference server uses a registry of files and URL’s to populate its data repository. This registry is a SQLite database that is read when the server is started. In this tutorial we will use the command-line client to create a registry similar to that used by 1kgenomes.ga4gh.org. Your system should have samtools installed, and at least 30GB to host the VCF and reference sets.

## Repo administrator CLI

The CLI has methods for adding and removing Feature Sets, Read Group Sets, Variant Sets, etc. Before we can begin adding files we must first initialize an empty database. The directory should be readable and writable by the current user, as well as the user running the server.

    ga4gh_repo init repo.db

This command will create a file `repo.db` in the current working directory. This file should stay relatively small (a few MB for thousands of files).

Now we will add a dataset to the registry, which is a logical container for the genomics data we will later add. You can optionally provide a description using the `--description` flag.

    ga4gh_repo add-dataset repo.db 1kgenomes --description "Variants from the 1000 Genomes project and GENCODE genes annotations"

## Add a Reference Set

It is possible for a server to host multiple reference assemblies. Here we will go through all the steps of downloading and adding the FASTA used for the Thousand Genomes VCF.

    wget ftp://ftp.1000genomes.ebi.ac.uk//vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz

This file is provided in `.gz` format, which we will decompress, and then with samtools installed on the system, recompress it using `bgzip`.

    gunzip hs37d5.fa.gz
    bgzip hs37d5.fa

This may take a few minutes depending on your system as this file is around 3GB. Next, we will add the reference set. 

    ga4gh_repo add-referenceset repo.db /full/path/to/hs37d5.fa.gz -d “NCBI37 assembly of the human genome” --ncbiTaxonId 9606 --name NCBI37 --sourceUri "ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz"

A number of optional command line flags have been added. We will be referring to the name of this reference set `NCBI37` when we later add the variant set.

## Add an ontology TODO

Ontologies provide a source for parsing variant annotations, as well as organizing feature types into ontology terms. This is a custom format created for this server.

ga4gh_repo add-ontology repo.db /srv/ga4gh/ga4gh-example-data/ontologymaps/sequence_ontology/sequence_ontology.txt

## Add sequence annotations

The GENCODE Genes dataset provides annotations for features on the reference assembly. These features are made available to the server by preparing the GENCODE genes GFF3 into an SQLite database. The script used to generate this file is available in the `scripts` directory of the source. This can take some time. You can skip this step by downloading a sequence annotation set made using this method [here](https://ga4ghstore.blob.core.windows.net/testing/gencode_v24lift37.db).

    wget ftp://ftp.sanger.ac.uk/pub/gencode/Gencode_human/release_24/GRCh37_mapping/gencode.v24lift37.annotation.gff3.gz
    gunzip gencode.v24lift37.annotation.gff3.gz
    python scripts/generate_gff3_db.py -i gencode.v24lift37.annotation.gff3 -o gencode.v24lift37.annotation.db

Now that the feature set has been downloaded and prepared, it can be added to the registry using the following command. Notice we have told the registry to associate the reference set added above with these annotations.

    ga4gh_repo add-featureset repo.db 1kgenomes /full/path/to/gencode.v24lift37.annotation.db --referenceSetName NCBI37

## Add the Thousand Genomes VCFs

The Thousand Genomes are publicly available on the EBI server. This command uses `wget` to download the "release" VCF to a directory named release.

    wget -m ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ -nd -P release -l 1

These files are already compressed and indexed, so we can add the directory to the registry using the following command. Again, notice we have referred to the reference set by name.

    ga4gh_repo add-variantset repo.db 1kgenomes /full/path/to/vcf/ --name release --referenceSetName NCBI37

## Add a BAM TODO

## Add a remote BAM TODO

## Start the server

Assuming you have set up your server to run using the registry file just created, you can now start or restart the server to see the newly added data. If the server is running via apache issue `sudo service apache2 restart`. You can then visit the landing page of the running server to see the newly added data.