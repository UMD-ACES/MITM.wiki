# Automatic Access

## What you need
* MITM Configuration File located in MITM/config (e.g. mitm.js). See [here](https://github.com/UMD-ACES/MITM/wiki/Multiple-config-files) about multiple MITM config files.

## What does it do?
* MITM compromises a honeypot by placing the credentials (username and password) used by the attacker's login attempt onto the container.
* **Important Note:** The container makes the ultimate decision. The container's /etc/ssh/sshd_config file has the ability to deny login credentials even though they may be valid (i.e. _DenyUsers root_)
* ## _**Compromise of the honeypot will only occur once per MITM instance.**_
  * Instance is defined as each executable run and thus must kill the MITM and restart it to re-enable automatic access.

## What are the options?
Normal Distribution  
* Mean: Mean number of login attempts
* Standard Deviation: Variation of values from the mean  

Fixed  
* Attempts: Fixed number of login attempts
