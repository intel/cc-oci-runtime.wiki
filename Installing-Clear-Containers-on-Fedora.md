1. Install cc-oci-runtime, please follow instructions in 
   
a. 
```
$ sudo dnf config-manager --add-repo http://download.opensuse.org/repositories/home:amshinde/Fedora_24/home:amshinde.repo
```
   
b. 
```
$ sudo dnf install cc-oci-runtime linux-container
```

2. Install docker 1.12

   a. 
```
sudo -E dnf config-manager --add-repo https://yum.dockerproject.org/repo/testing/fedora/24
```

   b. 
```
sudo dnf install docker-engine
```

3. Configure docker to be able to run Clear Containers

   a.
```
$ sudo mkdir -p /etc/systemd/system/docker.service.d/
```

   b. 
```
$ sudo vi /etc/systemd/system/docker.service.d/clr-containers.conf
```

   c. Add the following lines: 
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -D --add-runtime cor=/usr/bin/cc-oci-runtime --default-runtime=cor
Environment=http_proxy=http://proxy-chain.intel.com:911
Environment=ftp_proxy=http://proxy-chain.intel.com:911
Environment=https_proxy=http://proxy-chain.intel.com:911
Environment=socks_proxy=http://proxy-chain.intel.com:1080
```

   d. 
```
$ sudo systemctl daemon-reload
```

   e. 
```
$ sudo systemctl restart docker
```

4.Run a container:  
```
$ sudo docker run -ti fedora bash
```
