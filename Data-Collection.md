# Data Collection

## Login Attempts

* Current Timestamp
* Source IP address (attacker's IP)
* Authentication Method
* Username used for authentication
* Password OR public key

By default, this file is located in `/root/MITM_data/login_attempts`

## Logins

* Current Timestamp
* Source IP address (attacker's IP)
* Session ID

By default, this file is located in `/root/MITM_data/logins`

## Sessions / Streams

* Current Timestamp
* Session ID
  * Linked to the "Session ID" in the logins file
* Source IP address (attacker's IP)
* Destination IP address (container's IP)
* Container/Honeypot ID
* Authentication Method
* Username supplied
* Password OR public key

By default, the _folder_ is located in `/root/MITM_data/sessions/`. Inside this folder are each of the session files named using the Session ID. You may assume that each session ID generated is unique.





