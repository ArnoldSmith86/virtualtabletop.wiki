This page explains how to run virtualtabletop in a [Docker](https://www.docker.com/) container. Hopefully we can get this into the [Docker Hub](https://hub.docker.com/) but for now this is how you get it up and running:

Save this as `Dockerfile` in an empty directory (I use `/path/to/vtt` as an example):

```dockerfile
FROM node:15-alpine
RUN apk add curl unzip \
    && curl -LO https://github.com/ArnoldSmith86/virtualtabletop/archive/refs/heads/main.zip \
    && unzip main.zip \
    && curl -LO https://github.com/ArnoldSmith86/virtualtabletop-library/archive/refs/heads/master.zip \
    && unzip master.zip \
    && mv virtualtabletop-library-master/* virtualtabletop-main/library \
    && rm main.zip master.zip \
    && rmdir virtualtabletop-library-master \
    && apk del curl unzip \
    && cd virtualtabletop-main \
    && npm install --prod
EXPOSE 8272
VOLUME /virtualtabletop-main/save
WORKDIR /virtualtabletop-main
CMD ["npm", "start"]
```

Now run `docker build` to create an image (named `virtualtabletop` in this example):

`sudo docker build -t virtualtabletop /path/to/vtt`

Afterwards you can run it in a new container (also named `virtualtabletop`) like this:

`sudo docker run --name virtualtabletop -v vtt:/virtualtabletop-main/save -p 0.0.0.0:80:8272 virtualtabletop`

* `--name` names the resulting container. This can be anything you want.
* `-v` creates a persistent volume in `/var/lib/docker/volumes/vtt` to store save data.
* `-p` makes the internal port `8272` available from the outside of the machine as port `80`.