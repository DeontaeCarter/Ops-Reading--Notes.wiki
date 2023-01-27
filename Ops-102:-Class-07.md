[SSH Protocol](https://www.ssh.com/ssh/protocol/)

* What is the Secure Shell (SSH) Protocol?

1. SSH is a command interface tool method to remotely connect to another computer, using strong security and authentication protocols.  
* What are the typical uses of the SSH protocol?

1. Providing secure access for users and automated processes 
2. Interactive and automated file transfers 
3. Issuing remote commands managing network infrastructure

* How does the SSH protocol work?

1. SSH uses client-server protocol. Connection is started by the cilent requesting access to another comptuer through the SSH server. The server then send a public key to authorize both computers to begin the "conversation". Once that happens, the server sends out strong symmetric encryption and hashing algorithms to keep the conversation between the two secured.  

* How is the data kept safe when transmitted between the SSH client and server?

1. Uses strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm). **-(Tatu Ylonen: Proceedings of the 6th USENIX Security Symposium, pp. 37-42, USENIX, 1996).**

What is SFTP?

1. SSH File Transfer Protocol is a protocol that replaced the legacy FTP. This method is a means to transfer files securely. It prevents such attacks as Man-in-the-Middle (data interception) attacks. 

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

* What is Windows Remote Desktop Connection?

1. Is a procedure that gives a user the ability to connect to a Windows PC remotely.

What is RDP?

1. RDP gives the user to take complete control over a PC remotely. It's the protocol that Remote Desktop Connection and other similar applications that use RDP. 

* What is the RDP port number?

1. 3389

## Things I want to know more about

* Who invented RDP?