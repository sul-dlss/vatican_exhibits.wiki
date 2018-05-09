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
$ docker-compose run app
```

To access the instance first get the name of the instance

```sh
$ docker ps
CONTAINER ID        IMAGE                  COMMAND             CREATED             STATUS              PORTS               NAMES
f60427fb2b92        vatican_exhibits_app   "/usr/sbin/init"    4 minutes ago       Up 4 minutes                        vatican_exhibits_app_run_24
```

Now access a terminal

```sh
$ docker exec -it vatican_exhibits_app_run_24 /bin/bash
```

To shut down the container
```sh
$ docker kill vatican_exhibits_app_run_24
```