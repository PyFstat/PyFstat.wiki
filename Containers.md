# PyFstat Docker Container
Ready to use PyFstat containers are available at [Packages](https://github.com/PyFstat/PyFstat/packages)
- Builds on top of the [Python3.8 official docker image](https://hub.docker.com/_/python).
- Can be pulled using `docker pull` or `singularity pull --docker-login`.
- Requires a Personal Access Token with "read:packages" scope.

## How to get a Personal Access Token

[Link to the official instructions](https://help.github.com/es/github/authenticating-to-github/creating-a-personal-access-token)
### tl;dr
1. Create/log in into a git-hub account
2. Go to your profile settings (upper right corner, click your avatar and then `Settings`)
3. Go to Developer Settings
4. Go to Personal Access Tokens (PAT)
5. Generate a new token and select `read:packages` scope.

PATs differ from usual passwords in the sense that they can be revoked at any time. Hence, one could generate and revoke a PAT
every time a new version of the container has to be pulled, or store a PAT in a safe location and re-use it to pull new containers.


## Pulling a Container

We will describe how to pull containers from the git-hub registry using [Docker](https://docs.docker.com/) 
and [Singularity](https://sylabs.io/docs/). Both options require to log in into the container registry (i.e. you will be asked for a PAT!), being the only
difference how to actually perform such operation 

### Docker

[Link to the official instructions](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-docker-for-use-with-github-packages)
1. Login to the git-hub container registry using `docker login`. Use your git-hub user name as Username and a PAT as password:
```
cat ~/TOKEN.txt | docker login https://docker.pkg.github.com -u USERNAME --password-stdin
```
2. Use `docker pull docker.pkg.github.com/pyfstat/pyfstat/pyfstat:<tag>` to pull the [desired container](https://github.com/PyFstat/PyFstat/packages). Each container therein shows its own tag and pull commmand.


### Singularity

The operations are alike the Docker use case given that Singularity is compatible with Docker infrastructure:

`singularity pull --docker-login <container-filename> docker://docker.pkg.github.com/pyfstat/pyfstat/pyfstat:<tag>`

- `singularity pull` is the Singularity equivalent to `docker pull`
- `--docker-login` tells Singularity to login to a Docker registry
- `<container-filename>` is the name given to the pulled container. This is required as Singularity stores containers as SIF files
(i.e. a Singularity container is a file, no daemons are required).
- `docker://` tells Singularity to pull from a Docker registry (different kinds of registries are supported)

[Container tags](https://github.com/PyFstat/PyFstat/packages) work in the exact same way as for the Docker use case. 

## run a container

To run a container you have already pulled, you need to use the full image name
(as also helpfully listed by `docker images`):
```
docker run -it --rm docker.pkg.github.com/pyfstat/pyfstat/pyfstat
```
This will by default try to run the `latest` image if you have one.
For a named tagged image, try
```
docker run -it --rm docker.pkg.github.com/pyfstat/pyfstat/pyfstat:tag
```

If you pulled your container as `container_name.sif` using Singularity, we encourage to use
```
singularity exec container_name.sif <command to run> <args>
```
to run a particular command or 
```
singularity shell container_name.sif
```
to run an interactive shell.