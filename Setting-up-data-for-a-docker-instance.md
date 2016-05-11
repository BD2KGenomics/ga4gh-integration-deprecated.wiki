When first running the docker image one must provide the volume on the host that will provide the data.

    docker run -v /Users/david/ga4gh-data:/data -d -P --name ga4gh ga4gh-refserver

The SQL registry can be initialized externally:

    docker exec -t -i ga4gh ga4gh_repo init /data/repo.db

Absolute paths must be provided for the docker container.