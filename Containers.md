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
5. Generate a new token and select `read:packages` scope
6. Feed the newly generated PAT to `docker login` or singularity pull --docker-login`.