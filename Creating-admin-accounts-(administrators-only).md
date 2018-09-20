To setup administrator accounts for the application:

cd to the application:

```sh
$ cd /srv/app/current
```
Run the Spotlight task to setup an admin:

```sh
$ RAILS_ENV=production bundle exec rake spotlight:admin
```

You will be prompted for an email address and a password.

