# Service monitoring

The spotlight application runs under the Apache on port 80. It has a `/status` endpoint that can be monitored to ensure the application is running (e.g. by requesting http://host-name.example.com/status). There is also a `/status/all` endpoint to make sure the service dependencies of the application (e.g. the database, background job queue, etc) are running. In both cases, the monitoring should check that the page returns a `200 OK` status code.

The service dependencies can also be independently monitored:

- mariadb (running on port 3306)
- redis (running on port 6379)
- solr (running on port 8983)

# Application Data

Files uploaded through the application (e.g. masthead images, thumbnails, etc) are stored in `/srv/app/shared/public/uploads`. This directory should be regularly backed up.

The mariadb database should be [backed up](https://mariadb.com/kb/en/library/backup-and-restore-overview/).

The redis queue is used to manage short-lived background jobs and does not need to be persisted.

The data in Solr is ephemeral and does not need to be backed up. All data can be reindexed by clicking the "Reindex" button from each exhibit's `Dashboard > Items` page.

# High-availability architectures

The steps outlined in this documentation create a single-node VM running a single copy of all these services. This means there are many single-points of failure inherent in this architecture, and is a difficult architecture to scale-out to support large loads.

Therefore, we recommend several approaches for providing reliable service to end-users, including:

- Moving the mariadb service onto a separate machine (or, better, a clustered mariadb service)
- Moving the single-node Solr instance to a multi-node Solr cloud service
- Running up multiple copies of the Rails application server behind a load-balancer configured to run health-checks against the `/status` or `/status/all` endpoints. These application services should be configured to use the external mariadb and solr services. They will also need a shared filesystem for the `/srv/app/shared/public/uploads` directory, or need additional configuration to point the applications at a cloud-hosted filesystem (e.g. AWS S3 service). 
- Creating independent background worker machines, to ensure that large indexing jobs don't have a performance impact on other application services.

# Log Rotation

As use of the system increases, it is recommended to setup automatic log rotation as these log files will grow quite large. Logs recommended to rotate include:
 - `/srv/app/shared/log/production.log`
 - `/srv/app/shared/log/sidekiq.log`