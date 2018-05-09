From project root directory.

```sh
docker-compose run app
```

## To rebuild the box

```sh
$ docker-compose build app
```

Now to run the instance
```sh
$ docker-compose up app
```

Now access a terminal (in another session)

```sh
$ docker exec app /bin/bash
```
