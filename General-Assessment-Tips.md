A few techniques involving default AIX packages/services that you may find useful at various stages of your assessment.

# 1. Exploitation – getting your initial foothold:

The attack vectors available to you will completely depend on the server’s configuration and running services. You MAY find some of the services listed below running on AIX servers.

| Port        | Service           | Attack Vector  |
| ------------- |:-------------:| -----:|
| **21**      | FTP. | Brute force. _**Metasploit module:**_ auxiliary/scanner/ftp/ftp_login|
| **22**      | SSH. | Brute force. _**Metasploit module:**_ auxiliary/scanner/ssh/ssh_login|
| **23**      | Telnet. | Brute force. _**Metasploit module:**_ auxiliary/scanner/telnet/telnet_login|
| **512**      | rexec. | Brute force. _**Metasploit module:**_ auxiliary/scanner/rservices/rexec_login|
| **513**      | rlogin. | Brute force. _**Metasploit module:**_ auxiliary/scanner/rservices/rlogin_login|
| **80, 443** and countless others; this will vary depending on what additional software is installed on the server.      | Web. | Default passwords, brute force, shell uploads (WAR, jsp) etc.|