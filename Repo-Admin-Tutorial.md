1kg directions

# Repository administration

The GA4GH reference server uses a registry of files and URL’s to populate its data repository. This registry is a SQLite database that is read when the server is started. In this tutorial we will use the command-line client to create a registry similar to that used by 1kgenomes.ga4gh.org.

## Repo administrator CLI

The CLI has methods for adding and removing Feature Sets, Read Group Sets, Variant Sets, etc. Before we can begin adding files we must first initialize an empty database.

    ga4gh_repo init repo.db

This command will create a file `repo.db` in the current working directory. Now we will add a dataset, which is a logical container for the files. You can optionally provide a description using the `--description` flag.

# Now add a dataset and provide a helpful description

ga4gh_repo add-dataset repo.db 1kgenomes --description "Variants from the 1000 Genomes project and GENCODE genes annotations"

# Download the human reference genome

wget ftp://ftp.1000genomes.ebi.ac.uk//vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz

# Add this as a reference set to the server, this can take a few minutes

ga4gh_repo add-referenceset repo.db /run/shm/1000Genomes/reference/hs37d5.fa.gz -d “NCBI37 assembly of the human genome” --ncbiTaxonId 9606 --name NCBI37 --sourceUri "ftp://ftp.1000genomes.ebi.ac.uk//vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz"

# Add an ontology

ga4gh_repo add-ontology repo.db /srv/ga4gh/ga4gh-example-data/ontologymaps/sequence_ontology/sequence_ontology.txt

# Download a prepared sequence annotation set, it was parsed using `scripts/generate_gff3db.py`

wget https://ga4ghstore.blob.core.windows.net/testing/gencode_v24lift37.db

# Add this feature set to the repository

ga4gh_repo add-featureset repo.db 1kgenomes /srv/ga4gh/ga4gh-example-data/datasets/1kgenomes/sequenceAnnotations/gencode_v24lift37.db --referenceSetName NCBI37

# Download 1kg variant annotations

wget -m ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/supporting/functional_annotation/filtered -nd -P functional_annotation -l 1

# Add the variant set to the registry

ga4gh_repo add-variantset repo.db 1kgenomes /run/shm/1000Genomes/ann/functional_annotation/ --name functional_annotation --referenceSetName NCBI37

# Download the 1kg release VCFs

wget -m ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/ -nd -P release -l 1

# add the to the repository

ga4gh_repo add-variantset repo.db 1kgenomes /run/shm/1000Genomes/vcf/ --name release --referenceSetName NCBI37

DWG call

Run our own jupyter server? https://github.com/jupyterhub/jupyterhub

python repo_dev.py add-referenceset ga4gh-example-data/repo.db ~/1000Genomes/hs37d5.fa.gz --ncbiTaxonId 9606 --name NCBI37 --sourceUri "ftp://ftp.1000genomes.ebi.ac.uk//vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz"