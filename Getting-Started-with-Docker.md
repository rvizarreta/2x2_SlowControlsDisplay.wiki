Docker is a platform that uses container technology to package applications and their dependencies into portable, self-sufficient units. These containers can run consistently across different environments, streamlining the development and deployment process. Docker provides tools for creating and managing containers, with key components like Docker images (templates for containers), Docker Hub (a registry for sharing images), and Docker Compose (for defining multi-container applications). Docker promotes portability, isolation, and collaboration, making it easier for developers and DevOps teams to build, share, and run applications efficiently.

To install docker on the GPVM, we follow a similar process than for [Grafana](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Getting-Started-with-Grafana) or [InfluxDB](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Influx-DB). However, you might be in the situation where the Docker version is not up to date or it is old enough to not being usable or secure. To avoid this, let's do a fresh installation.

First, let's uninstall all docker instances present on the GPVM, notice that you must be a root user. If you have root authorization, then just do `ksu` to get root privileges. Uninstall any such older versions before attempting to install a new version, along with associated dependencies:

```bash
yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

If you are trying to uninstall a version that was installed using rpm, then you need to:

```bash
yum remove {package name: i.e. docker-ce-18.03.1.ce-1.el7.centos.x86_64}
```

You can see the name of packages by:

```bash
rpm -qa | grep docker
```

To install Docker we will use an .rpm package. You need to download a new file each time you want to upgrade Docker Engine.

* First, download the desire docker-ce version along with all the other docker dependencies following this link: https://download.docker.com/linux/centos/7/x86_64/stable/Packages/
* Now, place that file on the GPVM. If you don't know how to do it just follow this [link](https://github.com/rvizarreta/Mx2_AlignmentCalibration/wiki/Terminal-Pro-Tips).

Now that we have the .rpm in place, install all docker dependencies following this same structure:

```bash
sudo yum install /path/to/package.rpm
```

(FOR ALMA LINUX 9) In this case we won't be able to install docker because of strange issues. At Fermilab we can use podman, an open source tool available for AL9 that we install using yum. To see it first you need to display all the available versions using:

```bash
yum provides podman
```
Then you choose the one you want to install and do:

```bash
sudo yum install podman-2:4.6.1-7.el9_3.x86_64
```


Now Docker is installed but not started. To start just run:

```bash
systemctl start podman
```

You can also verify that Docker is running by:
```bash
podman run hello-world
```
You have now successfully installed and started Docker (Podman) Engine.

## Download images from the docker repo
We can also download images from the internet ready to be used using a `docker-compose.yml` file:

```bash
version: '3'

services:
  influxdb:
    image: influxdb:1.8.10
    container_name: acd-daq05-influxdb
    ports:
      - "18086:8086"
    networks:
      - acd-daq05-network
    volumes:
      - /data/influxdb:/var/lib/influxdb

networks:
  acd-daq05-network:
    external: true
```

This file will create an image from an online repository, giving a specific name to the container and mounting a volume to backup data.

We will need to create a network:

```bash
podman network create acd-daq05-network
```

Then we can just run the compose file:

```bash
podman-compose up -d
```

Also, we can run commands on the container image by:

```bash
podman exec -it acd-daq05-influx influx
```

We can also open a shell inside the container by:

```bash
podman exec -it acd-daq05-influxdb /bin/bash
```

## Install Podman for the first time
In case you are installing podman on a server, you can follow these instructions: https://podman.io/docs/installation

<img width="1019" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/f8f6c9b4-bf72-40b2-ad37-361d4c2cab1d">

