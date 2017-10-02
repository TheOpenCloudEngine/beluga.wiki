RHEL 버젼은 Docker EE 설치만 가능(비쌈). 설치시 Subscription 을 통해 발급받은 EE-URL 로 가능함.

```
$ export DOCKERURL='<DOCKER-EE-URL>'
```

Centos 버젼 설치.

```
--remove old version

sudo yum remove docker \
                  docker-common \
                  docker-selinux \
                  docker-engine

--setup repository
sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo


--optional

 sudo yum-config-manager --enable docker-ce-edge
$ sudo yum-config-manager --enable docker-ce-test

sudo yum install docker-ce



```