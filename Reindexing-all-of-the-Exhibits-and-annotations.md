cd to the application:

```sh
$ cd /srv/app/current
```
Run the Spotlight task reindex all exhibits as background jobs:

```sh
$ RAILS_ENV=production bundle exec rake reindex_later
```
