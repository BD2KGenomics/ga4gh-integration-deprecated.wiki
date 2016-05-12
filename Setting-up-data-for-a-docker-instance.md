The workflow for deploying a GA4GH reference server via Docker has been updated to reflect the newer SQL repo administration architecture. The following guide assumes that:
*  Docker is available and running on the target system, and is accessible via the `docker` command.
   (`sudo docker` may need to be typed instead on systems where that is the access pattern)
* The data files to be served out are available from some common directory, called here `$REPO_DIR`
  (so for example if your BAMs are at `/mnt/somedata/bam/*.bam` and your VCFs at `/mnt/somedata/vcf/*.vcf`,
  then `$REPO_DIR` would be set to `/mnt/somedata`.
* The Dockerhub image is available at `ga4gh/server:latest`. Note that other development versions of interest
  may exist, such as `macieksmuga/ga4gh-server-m2:docker2`. If the recommended image is not working correctly,
  please consult with the integration team for the location of an alternate image. 
* The environment variable `$REPO_DB` is set to `/srv/ga4gh/repo.db`, the location of the repo registry file inside the container.

1. Obtain and run the latest Docker image for the server,
   mounting your `$REPO_DIR` directory to the directory `/data` within the container, 
   and mapping the container's exposed port 80 to the host's port 80:
   ```
   docker run -d -p 80:80 --name ga4gh -v $REPO_DIR:/data ga4gh/server:latest
   ```

2. Run the `ga4gh_repo` application provided as part of the container to manage the data repository.
   The following is an example that adds a reference set, together with a dataset containing a sequence
   annotation feature set:
   ```
   docker exec ga4gh ga4gh_repo add-referenceset -n <name_of_referenceset> $REPO_DB /data/<path_to_FASTA_file>
   docker exec ga4gh ga4gh_repo add-ontology $REPO_DB /data/<path_to_sequence_ontology.txt>
   docker exec ga4gh ga4gh_repo add-dataset $REPO_DB <name_of_dataset>
   docker exec ga4gh ga4gh_repo add-featureset -R <name_of_referenceset> $REPO_DB <name_of_dataset> /data/<path_to_featureset_database>
   ```
   Where the featureset database was previously created from a corresponding `gff3` file. Note that
   **`<path_to_x>` is relative to $REPO_DIR**, so for example the file found on the host system at 
   `/mnt/somedata/1kgenomes/myVcf.vcf` becomes `/data/1kgenomes/myVcf.vcf` in the above commands.

3. Now spin up Apache on your newly created server:
   ```
   docker exec ga4gh apache2ctl start
   ```

4. More data may be added via further `docker exec ga4gh ga4gh_repo` commands, but won't be served out
   until apache is restarted on the container via:
   ```
   docker exec ga4gh apache2ctl restart
   ``` 

5. Direct shell access to the container running the GA4GH server (for debugging) can be obtained via:
   ```
   docker exec -i -t ga4gh /bin/bash
   ```

**Notes:**

* the directory containing the feature sets database, as well as other datasource databases, needs to have its group ownership set to `www-data` (via something like `sudo chgrp -R www-data <directory_containing_db>`)
 