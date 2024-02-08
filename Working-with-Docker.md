Together with the project there is also a `Dockerfile` and `docker-composer.yaml` file included.

You can use Docker to improve your development experience.

You can use Docked in one of the preferred ways:

## Complex solution

### Create image and run container

```bash
docker-compose build
docker-compose up
```

### Login to already running container

```bash
docker-compose exec web bash
```

### Create development environment

> This requires to login to the container first (check step above).

```bash
composer install
yarn install
yarn encore dev --watch
```

Site will be hosted at [localhost](http://localhost).

## Simplified variant

### Run container

> This will create an image and run container. Site will be hosted at [localhost](http://localhost).

```bash
make start
```

### Login to the container

```bash
make login
```

*Protip: type `make` without parameters to get list of all useful commands.*