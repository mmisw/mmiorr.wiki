## misc docker notes

### changing docker installation directory

Ref: http://stackoverflow.com/a/27169412/830737
```
sudo cp /etc/sysconfig/docker /etc/sysconfig/docker.orig
sudo vim  /etc/sysconfig/docker
      # add -g /xvdb/docker to OPTIONS:
      OPTIONS="--default-ulimit nofile=1024:4096 -g /xvdb/docker"
sudo service docker restart
```