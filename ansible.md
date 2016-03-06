# Install

## Wheezy backports

```
cat <<EOS | sudo tee /etc/apt/sources.list.d/wheezy-backports.list 
deb http://ftp.debian.org/debian wheezy-backports main
EOS
```

```
sudo apt-get update
sudo apt-get install ansible
```