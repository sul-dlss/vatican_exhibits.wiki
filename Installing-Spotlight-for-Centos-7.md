This document makes the following assumptions:
 - You (the installer) has root access to the machine
 - There is a non-root user that will run the application using Passenger

## Get ready for installation
All system packages should be up to date. The following `yum` packages should be installed:

```sh
$ yum install -y epel-release yum-utils java-1.8.0-openjdk-headless initscripts
$ yum-config-manager --enable epel
```

## Spotlight Dependencies

