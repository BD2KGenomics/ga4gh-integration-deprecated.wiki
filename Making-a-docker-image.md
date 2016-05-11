## Make a docker image on Mac OS X

This cookbook will help you get started building and accessing docker containers on Mac OS X.

###Glossary

container - A lightweight virtual machine that has all of the dependencies necessary to run the software it has within it.

image - a base for an instance running in a container, i.e. ubuntu

1. [Download and install Docker Toolbox](https://www.docker.com/products/docker-toolbox).

2. Run "Quick Start Terminal" at the end of the installer. 


    > Optionally: Add this to your bashrc or zshrc or run quick start terminal to use docker in the future. `eval $(docker-machine env default)`

    
3. Navigate to source directory with the Dockerfile 

    ```
    git clone https://github.com/ga4gh/server
    cd server
    ```
4. Build the docker image, setting the tag and pointing at the local directory.

    ```
    docker build -t ga4gh-refserver .
    ```
> If your system hangs `sending build context` check to see you don't have a lot of data in the local directory. Docker makes the current directory available when building the image. Add any files or directories to the `.dockerignore` that are not crucial to building from source.

5. List the newly built docker image.

    ```
    docker images
    ```
6. Find the IP your container is running at. This is the IP address of VirtualBox, and so it must be addressed to access the container from the host.

    ```
    docker-machine ip
    ```
7. Start the docker image.

    ```
    docker run -d -P --name ga4gh ga4gh-refserver
    ```
8. Find the port that the container has published.

    ```
    docker port ga4gh
    ```
9. Navigate to the IP:port/ga4gh in a web browser

> Optional: Access the container’s bash to debug `docker exec -t -i ga4gh /bin/bash`