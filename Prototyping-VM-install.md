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
$ docker-compose up vatican_exhibits_app
```

Now access a terminal (in another session)

```sh
$ docker exec app /bin/bash
```
## Troubleshooting

If you get an error like:

```sh
Insufficient space in download directory /var/cache/yum/x86_64/7/base
```
Then you likely need to clean up your docker space.

```sh
$ docker rm $(docker ps -qa)
```