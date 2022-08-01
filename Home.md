## Welcome to the starnet-docker wiki!

**PLEASE NOTE: This Wiki is still a work in progress, I'm working on getting the image fully documented.**

I'm writing this wiki to help people who have never worked with docker to give them a head start on containerization. The wiki is meant to help people with little/no knowledge of docker. Even if you know the basics, you can use this wiki to your advantage

To get started with Docker check out the [How to install Docker guide](https://github.com/thijsvanloef/starnet-docker/wiki/How-to-Install-Docker). There you will find how to install docker on Windows, MacOS and Ubuntu

## Quickstart

After [installing Docker](https://github.com/thijsvanloef/starnet-docker/wiki/How-to-Install-Docker) you can use the following steps to get to work right away!

First create 2 folders:

- **input**: an "input" folder in which you have the `.tif` files you wish to use.
- **output**: an "output" folder which the processed `.tif` files will be output.

After creating the folders, you can use this image using Docker run.

```bash
docker run \
    -v /path/to/input:/home/starnet/application/input \
    -v /path/to/output:/home/starnet/application/output \
    -e PARALLEL=false \
    -e STRIDE=128 \
    thijsvanloef/starnet-docker:latest
```

### Detailed Guide

For a more detailed guide, please go to [How to use the Docker Image](https://github.com/thijsvanloef/starnet-docker/wiki/How-to-use-the-Docker-Image) page that will go into detail on how to use the image.

### GPU Usage

For more advanced users, please go to [How to use the CUDA Image](https://github.com/thijsvanloef/starnet-docker/wiki/How-to-use-the-Cuda-Image) page that will go into detail on how to use the image in combination with a GPU (cuda).
