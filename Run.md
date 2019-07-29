# Launch MITM SSH server

## Networking

For the MITM SSH server to be in the middle of an active SSH connection, the incoming SSH traffic from the Internet to the Honeypot's SSH server must instead be redirected to the MITM SSH server. The MITM SSH server will then establish an SSH connection to the Honeypot's SSH server.

