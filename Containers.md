# PyFstat Docker Containers

Ready to use PyFstat containers are available from the GitHub Container registry
at `ghcr.io/pyfstat/pyfstat/pyfstat`; see the [Packages](https://github.com/PyFstat/PyFstat/packages) page.
- Builds on top of the [official Python docker image](https://hub.docker.com/_/python)
  (see the [Dockerfile](https://github.com/PyFstat/PyFstat/blob/master/Dockerfile) for the currently used version).
- Can be pulled using `docker pull` or `singularity pull` or `apptainer pull`.
- No login or access token is required any more.
- The `latest` tag is built from the current `master` branch; tagged releases are available as `X.Y.Z`
(the release tag `vX.Y.Z` without the leading `v`).

(Containers used to be published at `docker.pkg.github.com/pyfstat/pyfstat/pyfstat`. That registry has been shut down; please use the `ghcr.io` path above.)

## Pulling a Container

We will describe how to pull containers from the GitHub container registry using [Docker](https://docs.docker.com/)
and [Singularity](https://sylabs.io/docs/).
[Apptainer](https://apptainer.org/) should be a drop-in replacement for singularity in all commands.

### Docker

[Link to the official documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)

Use `docker pull ghcr.io/pyfstat/pyfstat/pyfstat:<tag>` to pull the [desired container](https://github.com/PyFstat/PyFstat/packages). Each container therein shows its own tag and pull command.


### Singularity

To pull, use:

`singularity pull <container-filename> docker://ghcr.io/pyfstat/pyfstat/pyfstat:<tag>`

- `singularity pull` is the Singularity equivalent to `docker pull`
- `<container-filename>` is the name given to the pulled container, usually with extension `.sif`. This is required as Singularity stores containers as SIF files
(i.e. a Singularity container is a file, no daemons are required).
- `docker://` tells Singularity to pull from a Docker registry (different kinds of registries are supported)

[Container tags](https://github.com/PyFstat/PyFstat/packages) work in the exact same way as for the Docker use case.
If you use Apptainer, replace `singularity` by `apptainer`.

## run a container

To run a container you have already pulled, you need to use the full image name
(as also helpfully listed by `docker images`):
```
docker run -it --rm ghcr.io/pyfstat/pyfstat/pyfstat
```
This will by default try to run the `latest` image if you have one, and start a Python session.
For a named tagged image, try
```
docker run -it --rm ghcr.io/pyfstat/pyfstat/pyfstat:tag
```
For an interactive shell instead, add `bash` at the end of the command.
The PyFstat source tree the image was built from is in `/pyfstat-repo`.

If you pulled your container as `container_name.sif` using Singularity, you can use
```
singularity exec container_name.sif <command to run> <args>
```
to run a particular command or
```
singularity shell container_name.sif
```
to run an interactive shell.

## Verifying a container

Containers of tagged releases come with signed
[build provenance attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
(the `latest` container, built from `master`, does not). They can be verified with the
[GitHub CLI](https://cli.github.com/) version 2.49.0 or newer:
```
gh attestation verify oci://ghcr.io/pyfstat/pyfstat/pyfstat:X.Y.Z --repo PyFstat/PyFstat
```
(you may need to run `docker login ghcr.io` first).