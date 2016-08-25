* Install the Clear Containers runtime:
```
$ sudo -E dnf config-manager --add-repo http://download.opensuse.org/repositories/home:amshinde/Fedora_24/home:amshinde.repo
$ sudo dnf install cc-oci-runtime linux-container
```

* Install docker 1.12
```
$ sudo -E dnf config-manager --add-repo https://yum.dockerproject.org/repo/testing/fedora/24
$ sudo rpm --import https://yum.dockerproject.org/gpg 
$ sudo dnf install docker-engine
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
$ sudo docker run -ti fedora bash
```

* Note that you can override the default runtime docker will use by specifying `--runtime $runtime` (`$runtime` can be either `cor` or `runc` (dockers default)). For example, to specify explicitly that you wish to use the Clear Containers runtime:

```
$ sudo docker run --runtime cor -ti fedora bash
```