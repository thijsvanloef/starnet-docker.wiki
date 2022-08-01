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
