# Installing Servers

## Goals

- consistent, robust, secure
- minimal maintenance
- others can fix problems when you're on holiday

## Creating a new server

1. Start with the latest Ubuntu LTS release (currently 18.04)
2. Use the community EBS, HVM image from Amazon
3. Install 2GB of swap space as per https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04
4. Set a useful hostname

```
    sudo su -
    hostname super-cool-host.openup.org.za
    echo super-cool-host.openup.org.za > /etc/hostname
```

5. Install dokku as per http://dokku.viewdocs.io/dokku/getting-started/installation/#installing-the-latest-stable-version
 - Make sure you finish installation to clean up the web-public installer or [manually remove the installer] (https://github.com/dokku/dokku/blob/master/contrib/dokku-installer.py#L151)
6. `echo laws.africa > /home/dokku/VHOST`
7. Setup `/home/dokku/.ssh/authorized_keys` to reflect an existing installation so we can all ssh in as the dokku user
