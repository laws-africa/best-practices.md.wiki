# Installing Servers

## Goals

- consistent, robust, secure
- minimal maintenance
- others can fix problems when you're on holiday

## Creating a new server

1. Start with the latest Ubuntu LTS release (currently 20.04)
2. Use the community EBS, HVM image from Amazon
3. Use a t4g.* family EC2 instance
3. Install 2GB of swap space as per https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-18-04
4. Install a sane locale: `sudo locale-gen en_GB.UTF-8; sudo update-locale`
4. Set `vm.overcommit_memory=1` with `sudo sysctl vm.overcommit_memory=1` and also set it at the end of `/etc/sysctl.conf` [ref](https://redis.io/topics/faq#background-saving-fails-with-a-fork-error-under-linux-even-if-i-have-a-lot-of-free-ram) and [ref](https://serverfault.com/questions/606185/how-does-vm-overcommit-memory-work)
4. Set a useful hostname

```
    sudo su -
    hostname super-cool-host.laws.africa
    echo super-cool-host.laws.africa > /etc/hostname
```

5. [Install dokku](http://dokku.viewdocs.io/dokku/getting-started/installation/#installing-the-latest-stable-version) and make sure you finish installation to clean up the web-public installer or [manually remove the installer](https://github.com/dokku/dokku/blob/master/contrib/dokku-installer.py#L151)
6. `echo laws.africa > /home/dokku/VHOST`
7. Setup `/home/dokku/.ssh/authorized_keys` to reflect an existing installation so we can all ssh in as the dokku user
8. Install lets-encrypt: `sudo dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git`
9. Install AWS host monitoring:

```
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
# copy aws-cw-agent-config.json from another host
# start the service
sudo amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:aws-cw-agent-config.json -s
```

10. Setup dokku logging to ship logs to AWS Cloudwatch Logs:

```
dokku logs:set --global vector-sink "aws_cloudwatch_logs://?stream_name={{label.com.dokku.app-name}}.{{label.com.dokku.dyno}}&group_name=dokku/{{label.com.dokku.app-name}}&encoding[codec]=text&region=eu-west-1"
dokku logs:vector-start
```