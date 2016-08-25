* Install pixman
```
$ sudo apt-update
$ sudo apt-get install libpixman-1-0
```

This will be required by the `qemu-lite` packaged installed automatically when you install `cc-oci-runtime`.

* Install the Clear Containers runtime:
```
$ sudo sh -c "echo 'deb http://download.opensuse.org/repositories/home:/amshinde/xUbuntu_16.04/ /' >> /etc/apt/sources.list.d/cc-oci-runtime.list"

# Install OBS key - note that this is not secure (https is not available)
$ cd /tmp
$ wget http://download.opensuse.org/repositories/home:/amshinde/xUbuntu_16.04/Release.key
$ sudo apt-key add Release.key
$ rm Release.key

$ sudo apt-get update
$ sudo apt-get install cc-oci-runtime
```

* Install docker 1.12
```
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates
$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
$ sudo sh -c "echo 'deb https://apt.dockerproject.org/repo ubuntu-precise main' >> /etc/apt/sources.list.d/docker.list"
$ sudo apt-get update
$ sudo apt-get purge lxc-docker
$ apt-cache policy docker-engine

# For aufs support
$ sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual

# only required if you are running an older Ubuntu LTS release
$ sudo apt-get install linux-image-generic-lts-trusty

$ sudo reboot
$ sudo apt-get install docker-engine
```

Reference: https://docs.docker.com/engine/installation/linux/ubuntulinux/ 

* Modify the runtime configuration

There is currently a minor packaging issue for the Ubuntu OBS packages meaning the following commands need to be run manually. Once this issue is resolved, we'll remove this section...

```
$ cd /usr/share/clear-containers/
$ sudo rm clear-containers.img
$ sudo ln -s clear-*-containers.img clear-containers.img
$ sudo sed -ie 's!"image":.*$!"image": "/usr/share/clear-containers/clear-containers.img",!g' /usr/share/defaults/cc-oci-runtime/vm.json
```

* Configure docker to use Clear Containers by default

```
$ sudo mkdir -p /etc/systemd/system/docker.service.d/
$ sudo vi /etc/systemd/system/docker.service.d/clr-containers.conf

[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -D --add-runtime cor=/usr/bin/cc-oci-runtime --default-runtime=cor
```

* Increase limits

If you are running a recent enough kernel (4.3+), you should consider increaseing the `TasksMax=` systemd setting. Without this, the number of Clear Containers you are able to run will be limited:

```
$ cd /etc/systemd/system/docker.service.d/
$ sudo vi /etc/systemd/system/docker.service.d/clr-containers.conf

[Service]
# Allow maximum number of containers to run.
TasksMax=infinity
```

* Restart the docker systemd service
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
```

* You are now ready to run Clear Containers. For example:  
```
$ sudo docker run -ti ubuntu bash
```

* Note that you can override the default runtime docker will use by specifying `--runtime $runtime` (`$runtime` can be either `cor` or `runc` (dockers default)). For example, to specify explicitly that you wish to use the Clear Containers runtime:

```
$ sudo docker run --runtime cor -ti ubuntu bash
```