# Docker Registry

A Docker Registry is a storage and distribution system for named Docker images. The same image might have multiple different versions, identified by their tags. A Docker registry is organized into Docker repositories, where a repository holds all the versions of specific images. 
The registry allows Docker users to pull images locally and push new images into the registry.
To pull an image from an on-premises registry we run the command
```bash
docker pull <image-name>:tag
```

## DockerHub
DockerHub is a hosted registry solution by Docker Inc. Besides public and private repositories, it also provides automated builds, organization accounts, and integration with source control solutions like Github.

## Public Registry

A public registry is accessible by anyone running Docker, and image names include the organization/username.
For example, the images that we have been pulling in the previous labs included the organization name "Opstree" and then the image name like ```opstree/empms-db```. 

When we write the command:-
```bash
docker pull opstree/empms-db:1.0
```

With this command, an image with tag 1.0 is pulled from the Docker Hub to your local machine.




