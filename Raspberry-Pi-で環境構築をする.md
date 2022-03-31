
## 元となるイメージ

```
Raspberry Pi OS Lite
Release date: January 28th 2022
System: 32-bit
Kernel version: 5.10
Debian version: 11 (bullseye)
Size: 482MB
```

## docker のインストール

```
$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh
$ rm get-docker.sh

$ sudo usermod -aG docker ${USER}
```

## docker-compose のインストール

```
$ sudo apt-get install libffi-dev libssl-dev
$ sudo apt install python3-dev
$ sudo apt-get install python3 python3-pip

$ sudo pip3 install docker-compose
$ sudo systemctl enable docker
```

## git のインストール

```
$ sudo apt-get install git
```

