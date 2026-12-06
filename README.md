# Docker Hub Composer 2.3.10 PHP 8.1

Docker image with Composer 2.3.10 on PHP 8.1 (Alpine), based on the
[official](https://github.com/composer/docker) Composer image.

[Docker Hub](https://hub.docker.com/r/mgschwandtner/composer-2.3.10-php8.1)

## Usage

```sh
# version 1.0.1
docker run -it mgschwandtner/composer-2.3.10-php8.1:1.0.1
```

## Deploying a new version

```sh
# build the image
docker build -t mgschwandtner/composer-2.3.10-php8.1:{TAG} .

# push the image to Docker Hub
docker push mgschwandtner/composer-2.3.10-php8.1:{TAG}
```
