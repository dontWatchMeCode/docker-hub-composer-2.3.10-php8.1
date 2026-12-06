# Docker Hub Composer 2.3.10 PHP 8.1

Docker image with Composer 2.3.10 on PHP 8.1 (Alpine). It reuses the install steps
from the [official Composer image](https://github.com/composer/docker).

[Docker Hub](https://hub.docker.com/r/mgschwandtner/composer-2.3.10-php8.1)

## Usage

```sh
docker run --rm mgschwandtner/composer-2.3.10-php8.1:1.0.1 composer --version
```

## Deploying a new version

```sh
TAG=1.0.2
docker build -t "mgschwandtner/composer-2.3.10-php8.1:$TAG" .
docker push "mgschwandtner/composer-2.3.10-php8.1:$TAG"
```
