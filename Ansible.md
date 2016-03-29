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

### Copy / paste

```
sudo apt-get update && sudo apt-get install pwgen
```

```
getent passwd 1001 && echo -e "\n@@@@@@@@@@@@@@@@@@@@@@@@@@@\n@ User 1001 already exists! \n@@@@@@@@@@@@@@@@@@@@@@@@@@@"
```

```
sudo useradd -m -c "Ansible user" -s /bin/bash -u 1001 ansible
echo ansible:$(pwgen -sy 32 1) | sudo chpasswd
sudo touch /etc/sudoers.d/ansible && sudo chmod 440 /etc/sudoers.d/ansible
cat <<EOS | sudo tee /etc/sudoers.d/ansible 1>/dev/null
ansible ALL=NOPASSWD: ALL
EOS
sudo mkdir -p /home/ansible/.ssh && sudo chmod 700 /home/ansible/.ssh && sudo chown ansible:ansible /home/ansible/.ssh
cat <<EOS | sudo tee -a /home/ansible/.ssh/authorized_keys 1>/dev/null
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCyrL8a+/xcPNl7NAMfH3wjAXVzUBALeJjMVrb4+Ev9jfyvRDjQBGaBFGuuJ/NgErivkNhnQRFiZDbsFg2zl9aZAcd+nGuegwczEIle5QcjIwNh5RHlA9OP/nJGUYPF6gBZ7OnbqLLhwugGtnFCYReKY30Ds1vpFnkx1fvigAmEyxFn1q1L+fJebb2/DDHxGtz3eV9uSEFCRU2q2jGho8gdjB7Mi0D/SoFJXp5xHvOpmutrmCOc8CeosHTSEFon9EcSWT0l8hUC7Ndz001ukZK2lyHzH1ge3UKJoA7hFdzNn0W37rv7onzBZUDo1NM/O590XS+oyFCi8X3vwLiR7u8P ansible@vz-automation
EOS
```
## Example

Thanks to: https://serversforhackers.com/an-ansible-tutorial

Install `nginx` whith sudo, askink for password

```
ansible all -s -K -m apt -a 'pkg=nginx state=installed update_cache=true'
             ^  ^
        sudo |  | ask for password
```
