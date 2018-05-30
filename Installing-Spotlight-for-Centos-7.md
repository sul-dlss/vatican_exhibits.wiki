This document makes the following assumptions:
 - You (the installer) has root access to the machine
 - There is a non-root user that will run the application using Passenger (`centos`)

This installation process has been automated and tested using [Docker](https://www.docker.com/) and the provided [Dockerfile](https://github.com/sul-dlss/vatican_exhibits/blob/master/Dockerfile)

## Get ready for installation
All system packages should be up to date. Install required packages:

Run as root: https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/000-system-setup.sh

## Install RVM (Ruby Version Manager)

Run as root: https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/001-install-rvm.sh

## Download Solr

Run as root: https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/009-download-solr.sh

## Install additional dependencies and setup services

Copy https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/sidekiq.service to `/usr/lib/systemd/system/sidekiq.service`

Run as root: https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/010-install_dependencies.sh

## Install application dependencies

Do not run as root. Run as application user. In our scripts, the application user is `centos`

https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/100-install_app_dependencies.sh

This is it! You should have all of the needed dependencies installed. 

## Reboot to start services
Next reboot so that the services you created are restarted.
```sh
$ shutdown -r now
```

For the first run of the application, run the following (as root): https://github.com/sul-dlss/vatican_exhibits/blob/master/system-setup/first-run.sh

### Additional things

You may need to make some changes to the selinux setup. We have experienced needing to modify httpd_sys_content_t with:
```
$ sudo chcon -R -h -t httpd_sys_content_t /srv/app
```