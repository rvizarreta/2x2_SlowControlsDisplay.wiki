Docker Compose is a tool for managing multi-container Docker applications. It uses a YAML file (compose.yaml) to define the services, configurations, and dependencies of our application. With a simple command (docker compose up), we can start and run all your containers, making it easy to deploy and manage complex applications. For our application, we just need to do:

```bash
docker compose build
docker compose up
```
Or simply:

```bash
docker compose up --build
```
![image](https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/a428ee95-c1fa-4536-aab6-89167164fdca)

The typical workflow with Docker involves the following steps:

* **Write Dockerfile:** Create a Dockerfile, which is a script that contains instructions for building a Docker image. The Dockerfile specifies the base image, necessary dependencies, environment variables, and commands to run.

* **Build Image:** Use the docker build command to build an image based on the Dockerfile. This involves pulling the base image, applying the instructions from the Dockerfile, and creating layers that represent the filesystem changes.

* **Run Container:** Once the image is built, you can use the docker run command to create and run a container based on that image.

When you use a compose file like the one we are using for backend and frontend, it essentially combines the steps of building the images and running the containers into a single command. 

To run this without needing to ksu (get root privilege), you need to be within the docker group. To see what groups you are on, just use the command `groups`. In case you are not in the docker group, a root user needs to add you by:

```bash
usermod -aG docker $USER
```

To see who is on the docker group:
```bash
grep '^docker:' /etc/group
```

### Podman Usage
In case you use podman (as we do on AL9), you need to allow rootless access by changing the `/etc/containers/storage.conf` configuration file. You just need to uncomment and change this line:

```bash
rootless_storage_path = "/var/lib/user/$USER/containers/storage"
```
The reason behind this is described [here](https://www.redhat.com/sysadmin/nfs-rootless-podman), but essentially containers are now stored out of the NFS area on /var due to issues with the NFS file system.

## Useful Commands
Also, here are some useful Docker commands:

List running containers:
```bash
docker ps
```

List all containers (including stopped ones):
```bash
docker ps -a
```

Stop a running container:
```bash
docker stop container_id
```

Remove a container:
```bash
docker rm container_id
```

List all Docker images:
```bash
docker images
```

Remove a Docker image:
```bash
docker rmi image_name:tag
```

Remove stopped containers:
```bash
podman rm $(podman ps -a -q)
```

Prune unused Docker objects (containers, images, networks, and volumes):
```bash
docker system prune
```

We can also look into the file structure of a docker image by:

```bash
docker exec <container_name> ls /
```

You can also see the contents of a specific file by

```bash
docker exec <container_name> cat /path/to/file
```
You can also print the log files in the background using:

```bash
nohup podman logs -f <container name> >> logs.txt 2>&1 &
```

Then you can get the background process and kill it if required:

```bash
ps aux | grep 'podman logs -f '
kill <process number>
```







