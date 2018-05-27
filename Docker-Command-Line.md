# Docker Command Line

A quick cheatsheet of common Docker commands
https://docs.docker.com/engine/reference/commandline/cli/

### Run a command in a new docker container
The docker run command first creates a writeable container layer over the specified image, and then starts it using the specified command.
```
docker run <image>
docker run -name <name> <image>
```
https://docs.docker.com/engine/reference/commandline/run/

