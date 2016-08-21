* Install the Clear Containers runtime:
```
$ sudo -E dnf config-manager --add-repo http://download.opensuse.org/repositories/home:amshinde/Fedora_24/home:amshinde.repo
$ sudo dnf install cc-oci-runtime linux-container
```

* Install docker 1.12
```
$ sudo -E dnf config-manager --add-repo https://yum.dockerproject.org/repo/testing/fedora/24
$ sudo dnf install docker-engine
```

* Configure docker to be able to run Clear Containers by default

```
$ sudo mkdir -p /etc/systemd/system/docker.service.d/
$ sudo vi /etc/systemd/system/docker.service.d/clr-containers.conf

[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -D --add-runtime cor=/usr/bin/cc-oci-runtime --default-runtime=cor
Environment=http_proxy=http://proxy-chain.intel.com:911
Environment=ftp_proxy=http://proxy-chain.intel.com:911
Environment=https_proxy=http://proxy-chain.intel.com:911
Environment=socks_proxy=http://proxy-chain.intel.com:1080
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
