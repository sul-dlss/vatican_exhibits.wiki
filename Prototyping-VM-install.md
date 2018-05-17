## To (re)build the box

```sh
$ docker-compose build app
```

## Running the instance

### with just console access
From project root directory.

```sh
docker-compose run app
```

You can then log in as `root` (password: `root`), or the application user `centos` (password: `centos`).

### with the full system / port forwarding to the host / etc 

Launch the instance:
```sh
$ docker-compose up app
```
Take note of the container name (e.g. `vatican_exhibits_app_1`)

Now access a terminal (in another session)

```sh
$ docker exec -it CONTAINER_NAME /bin/bash # -it options give an [i]nteractive [t]ty
```
Run the "first run" bash script

```sh
[root@b5166da09199 /]# /app/first-run.sh
```

You can then access the application at http://localhost:8080/ (from your docker host) or http://localhost:80 (from within the docker container).

## Troubleshooting

If you get an error like:

```sh
Insufficient space in download directory /var/cache/yum/x86_64/7/base
```
Then you likely need to clean up your docker space.

```sh
$ docker rm $(docker ps -qa)
```

Pruning can also free up space

```sh
$ docker system prune
```