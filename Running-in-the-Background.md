# Running the MITM in the background

## Prerequisites
* nohup <- this is a command to background tasks
* MITM

## Options
Option 1: This is the minimal configuration to run the MITM in the background.  
`nohup node [full path to ./mitm/index.js] HACS20X_Test 10000 172.20.0.2 101 [auto-access true/false] [mitm config name] 2>&1 &`  
* Returns a number which is the Process ID (PID)
* It will place a file called nohup.out in the current working directory where any output from the MITM will be stored.

Option 2: Redirecting standard out and standard err to a file  
`nohup node [full path to ./mitm/index.js] HACS20X_Test 10000 172.20.0.2 101 [auto-access true/false] [mitm config name] > mitm_file 2>&1 &`  
* Returns a number which is the Process ID (PID)
* It will place a file called mitm_file in the current working directory where any output from the MITM will be stored.

Option 3: Disregarding all output from the MITM  
`nohup node [full path to ./mitm/index.js] HACS20X_Test 10000 172.20.0.2 101 [auto-access true/false] [mitm config name] > /dev/null 2>&1 &`  
* Returns a number which is the Process ID (PID)

## Kill the MITM in the background
* Run `kill <PID>` where PID is the number returned upon executing the `nohup` command