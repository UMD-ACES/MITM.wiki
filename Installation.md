# MITM Installation

## Install Process

```
git clone https://github.com/UMD-ACES/MITM
```

Installation script is provided in [install.sh](https://github.com/UMD-ACES/MITM/blob/master/install.sh) in the repo root directory. To run it:

```
cd ./MITM
sudo ./install.sh
```
(requires root user permissions)

## Script Details
(You don't need to run this if you are using the install script, this is an explanation of the script)
* Installation of necessary tools
  * `sudo apt-get install -y sudo build-essential curl php-cli gcc g++ make`
* Installation of node.js and npm
  * `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
  * `sudo apt-get install -y nodejs`
* Change to the MITM directory
* Install necessary packages
  * `npm install`
  * This will add the _node_modules_ directory with the packages