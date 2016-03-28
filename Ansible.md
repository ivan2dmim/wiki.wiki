# Install

Ansible is only available on wheezy backports
```
cat <<EOS | sudo tee /etc/apt/sources.list.d/wheezy-backports.list 
deb http://ftp.debian.org/debian wheezy-backports main
EOS
```
Install package
```
sudo apt-get update
sudo apt-get install ansible
```

Backup original ansible hosts file
```
sudo mv /etc/ansible/hosts /etc/ansible/hosts.orig
```

## Create Ansible user

Add new user

    $ sudo useradd -m -c "Ansible user" -s /bin/bash -u 1001 ansible

Set random password

    $ echo ansible:$(pwgen -sy 32 1) | sudo chpasswd

Allow sudo without password

    $ cat <<EOS | sudo tee /etc/sudoers.d/ansible
    ansible ALL=NOPASSWD: ALL
    EOS


## Example

Thanks to: https://serversforhackers.com/an-ansible-tutorial

Install `nginx` whith sudo, askink for password

```
ansible all -s -K -m apt -a 'pkg=nginx state=installed update_cache=true'
             ^  ^
        sudo |  | ask for password
```
