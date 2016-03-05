# Install Gogs on Debian 7 (64-Bit only!)

## Install from package

Because packager.io uses HTTPS, install required transport

    sudo apt-get update
    sudo apt-get install apt-transport-https

Add repository

    wget -qO - https://deb.packager.io/key | sudo apt-key add -
    echo "deb https://deb.packager.io/gh/pkgr/gogs wheezy pkgr" | sudo tee /etc/apt/sources.list.d/gogs.list

Install package

    sudo apt-get update
    sudo apt-get install gogs
