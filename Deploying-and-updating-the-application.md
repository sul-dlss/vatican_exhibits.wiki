This application is built to be deployed using Capistrano. This allows for administrators to deploy updates to the application using their local computer and their SSH credentialed sessions.

## Prerequisites
To get started using Capistrano to deploy this application, first you will need to install some required software on your local computer. Ruby, Rails, and Bundler are required software.

### Installing Ruby, Git, Rails, and Bundler
Recommend installing Ruby with either RVM or rbenv. The instructions here: https://gorails.com/setup should get you setup for all of those.

### Clone the Vatican_Exhibits Git repository
```sh
$ git clone https://github.com/sul-dlss/vatican_exhibits.git
```

Next, change into the `vatican_exhibits` directory:
```sh
$ cd vatican_exhibits
```

## Deploying the application
Make sure you have the latest changes from `master`
```sh
$ git pull origin master
```

Deploy the application
```sh
$ bundle exec cap vatican deploy
```
You will be prompted for your username, the server name, and the port to use. ** Make sure that you are deploying as the application user `centos`. It may be necessary to use an ssh key rather than a password based login**

## Updating Solr

If the solr configuration in the `./solr/config` directory have changes, they also need to be synchronized with the solr service. Copy the files from `./solr/config` to the solr data directory (`/opt/solr/server/solr/blacklight-core/conf`, by default), copy the `/opt/solr/server/solr/blacklight-core/conf/schema.xml` file to `/opt/solr/server/solr/blacklight-core/conf/managed-schema`, and restart the `solr` service.