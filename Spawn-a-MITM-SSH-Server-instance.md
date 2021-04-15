# Launch a MITM SSH server

## Requisites

* Each MITM SSH Server instance is associated with a container/honeypot (specified with the command line arguments).
* The MITM SSH Server software will be running on the host OS instead of the guest OS.
  * This indicates that the MITM processes will show up in the Proxmox Host's processes list but it will not show inside the container's processes list. The container will thus not have access to the MITM SSH server processes.


## Networking

For the MITM SSH server to be in the middle of an active SSH connection, the incoming SSH traffic from the Internet to the Honeypot's SSH server must instead be redirected to the MITM SSH server. The MITM SSH server will then establish an SSH connection to the Honeypot's SSH server.

Original SSH Connection:  
<img width="619" alt="Screen Shot 2019-07-29 at 9 46 48 PM" src="https://user-images.githubusercontent.com/17655081/62094237-672f7c00-b24a-11e9-8b82-d4f2e17a5cda.png">

With MITM:  
<img width="612" alt="Screen Shot 2019-07-29 at 9 51 50 PM" src="https://user-images.githubusercontent.com/17655081/62094430-1c623400-b24b-11e9-8d72-7fdaffed7e19.png">

A firewall rule is then required to redirect the incoming SSH traffic from the Internet to its respective MITM SSH server instance running on the Proxmox Host.
* Each MITM SSH Server instance must use a different port between 1024 and 65535.

## Configuration

Copy the MITM example config file inside the config folder (`mitm_example.js`) and name it `mitm.js`. See the README in the project repository to understand all of the possible options that the config file offers.

## Start a MITM SSH Server instance (foreground)

`node [full path to ./mitm/index.js] class_groupID port container_ip container_id [autoAccessEnable] [config_file]`

Example A:
`node [full path to ./mitm/index.js] HACS200_1A 10000 172.20.0.2 101`

Example B:
`node [full path to ./mitm/index.js] HACS200_1A 10000 172.20.0.2 101 true`

Example C (view setting up multiple config files here):
`node [full path to ./mitm/index.js] HACS200_1A 10000 172.20.0.2 101 true mitm_101.js`

*See this [page](https://github.com/UMD-ACES/MITM/wiki/Running-in-the-Background) to start a MITM SSH Server instance in the background*
