The workflow for deploying a GA4GH reference server via Docker has been updated to reflect the newer SQL repo administration architecture. The following guide assumes that:
*  Docker is available and running on the target system, and is accessible via the `docker` command.
   (`sudo docker` may need to be typed instead on systems where that is the access pattern)
* The data files to be served out are available from some common directory, called here `$REPO_DIR`
  (so for example if your BAMs are at `/mnt/somedata/bam/*.bam` and your VCFs at `/mnt/somedata/vcf/*.vcf`,
  then `$REPO_DIR` would be set to `/mnt/somedata`. In addition, the repository's database
  registry, `repo.db` will be stored in this directory.
* The Dockerhub image is available at `ga4gh/server:latest`. Note that other development versions of interest
  may exist, such as `macieksmuga/ga4gh-server-m2:docker2`. If the recommended image is not working correctly,
  please consult with the integration team for the location of an alternate image.

1. Obtain and run the latest Docker image for the server to initialize the `repo.db` registry,
   mounting the host's `$REPO_DIR` directory to the directory `/data` within the container,
   then automatically removing the spent container once it's done executing via the `--rm` directive. 
   ```
   docker run --rm -v $REPO_DIR:/data ga4gh/server:latest ga4gh_repo init /data/repo.db
   ```

2. Run the `ga4gh_repo` application provided as part of the container to manage the data repository.
   The following is an example that adds a reference set, together with a dataset containing a sequence
   annotation feature set:
   ```
   docker run --rm -v $REPO_DIR:/data ga4gh/server:latest ga4gh_repo add-referenceset -n <name_of_referenceset> /data/repo.db /data/<path_to_FASTA_file>
   docker run --rm -v $REPO_DIR:/data ga4gh/server:latest ga4gh_repo add-ontology /data/repo.db /data/<path_to_sequence_ontology.obo> -n <name for ontology>
   docker run --rm -v $REPO_DIR:/data ga4gh/server:latest ga4gh_repo add-dataset /data/repo.db <name_of_dataset>
   docker run --rm -v $REPO_DIR:/data ga4gh/server:latest ga4gh_repo add-featureset -R <name_of_referenceset> /data/repo.db <name_of_dataset> /data/<path_to_featureset_database> --ontologyName <ontology name>
   ```
   Where the featureset database was previously created from a corresponding `gff3` file. Note that
   **`<path_to_x>` is relative to $REPO_DIR**, so for example the file found on the host system at 
   `/mnt/somedata/1kgenomes/myVcf.vcf` becomes `/data/1kgenomes/myVcf.vcf` in the above commands.
   
   There are more commands to run if you want to include variant sets and read group sets. See the documentation [here](http://ga4gh-reference-implementation.readthedocs.io/en/latest/demo.html#host-the-1000-genomes-vcf) for details on running the individual commands to set up the repository.


3. Now spin up Apache on your newly created server, 
   mapping the container's exposed port 80 to the host's port 80:
   ```
   docker run -d -p 80:80 --name ga4gh -v $REPO_DIR:/data ga4gh/server:latest
   ```

   All the usual challenges apply for the configuration of the apache server. See [here](http://ga4gh-reference-implementation.readthedocs.io/en/latest/installation.html#deployment-on-apache) for some tips to get you started. Also note that you may need to open more ports if you are running your docker image inside of a Azure or an AWS VM.
   

4. Direct shell access to the container running the GA4GH server (for debugging) can be obtained via:
   ```
  docker exec -t -i ga4gh /bin/bash
   ```

**Notes:**

* the directory containing the feature sets database, as well as other datasource databases, 
  needs to have its group ownership set to `www-data` 
  (via something like `sudo chgrp -R www-data <directory_containing_db>`)
* It may help to alias the insanely long docker command to invoke the `ga4gh_repo` configuration tool
  as follows: 
  ```
  alias ga4gh_repo='sudo docker run --rm -v $PWD:/data ga4gh/server:latest ga4gh_repo'
  ```