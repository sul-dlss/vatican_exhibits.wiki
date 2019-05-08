Make sure you are first the application user, `centos` in many cases

cd to current directory:
```sh
$ cd /src/app/current
```
Then clear cache:

```sh
$ RAILS_ENV=production bundle exec rake tmp:cache:clear
```