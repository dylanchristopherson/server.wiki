Get docker setup:

https://docs.docker.com/install/linux/docker-ce/fedora/#install-using-the-repository

Docker issue with Fedora 31:

https://github.com/docker/cli/issues/297

### Building and running dockerfiles

`docker build -t <container-name> .`

`docker run -it <container-name> /bin/bash`     // This will allow me to spin up any container and not have to worry about if there is something to keep it alive!

`docker build -t <container-name> . -f <dockerfile>.Dockerfile`

### Running nginx container

Basic dockerfile

```
FROM nginx
```

After building the dockerfile

`docker run --name <container-name> -p 80:80 -d <image-name>`

**Building off the original image**

https://jayvanblaricum.medium.com/make-a-static-webpage-with-docker-and-a-custom-nginx-image-b167f7c06c9f

