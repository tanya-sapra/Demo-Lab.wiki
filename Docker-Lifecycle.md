# Welcome to the Docker Lifecycle wiki!

# Docker Container Lifecycle

Containers are very fast and boot up quickly because they don't need the extra load of a hypervisor in comparison to the virtual machines because they run directly within the host machine's kernel. Now first let's understand the Docker Container Lifecycle.

<img src="https://github.com/tanya-sapra/Demo-Lab/blob/main/images/Lifecycle.png" width="600" height="400">

## Docker Container Lifecycle Management

When you work with containers, there are different states that you will come across. The states are as follows:
1. Created: The container is only created but it has not yet started
2. Running: The container is running with all its processes
3. Paused: The process inside the container have been paused
4. Stopped: The process inside the container have been stopped 
5. Deleted: The container is in a dead state

## Docker Image

Docker image is a read-only template with instructions for creating a Docker container. We pull the image from the docker registry. Docker hub contains many pre-built images that you can pull and try without needing to define and configure your own.
The command to pull the image is:
		
                                    docker pull [OPTIONS] NAME[:TAG|@DIGEST]

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerPull.png)

The command to view the pulled images is:
		
                                    docker images

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerImages.png)

## Docker Run

Docker run command first creates a writable layer over the specified image, and then starts it using the specified command. That is, docker run is equivalent to the API /containers/create then /containers/(id)/start.
The "docker run" command is:

                                    docker run [options] IMAGE [COMMAND] [ARG..]

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerRun.png)

The name of the image is the only required argument to run the docker run command. Also if the image is not present on the local system, it is then pulled from the docker registry.

The command to view running Docker containers is:

                                    docker ps

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerPS.png)

The command to view all containers whether running or stopped we run the command:

                                    docker ps -a

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerAll.png)

## Docker start

Docker start command will start one or more stopped containers. The command is:

                                   docker start [OPTIONS] CONTAINER [CONTAINER...]

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerStart.png)

## Docker stop

Docker stop command will stop one or more running containers. The command is:

                                   docker stop [OPTIONS] CONTAINER [CONTAINER...]

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerStop.png)

## Docker kill

Docker kill command will kill one or more running containers. The command is:

                                   docker kill [OPTIONS] CONTAINER [CONTAINER...]

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerKill.png)

## Running container in Foreground

When a docker run command is run without giving any options, the root process is started in the foreground. This means that any input, output, or error from the root processes are attached to the terminal session.

                                   docker run IMAGE

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerForeground.png)

## Running container in Background

When we want the container running even if we exit the terminal we have to run the container in the background or as we say detach mode in docker. To run the container in detach mode we attach the "d" flag in the command.

                                   docker run -d/--detach IMAGE

![](https://github.com/tanya-sapra/Demo-Lab/blob/main/images/DockerBackground.png)
