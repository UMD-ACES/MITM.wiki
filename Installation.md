# MITM Installation

## Script
[install.sh](https://github.com/UMD-ACES/MITM/blob/master/install.sh) in the root directory

## Script Details
* Installation of necessary tools
  * `apt-get install -y sudo build-essential curl php-cli gcc g++ make`
* Installation of node.js and npm
  * `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
  * `sudo apt-get install -y nodejs`
* Change to the MITM directory
* Install necessary packages
  * `npm install`
  * This will add the _node_modules_ directory with the packages