By default, this application allows for open read access to all annotations. Create, update, and delete is restricted though to users of the API who provide an `Authorization` header with the configured API key.

```sh
$ curl -X POST -H "Authorization: test123" http://127.0.0.1:3000/annotations
```