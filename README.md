# ssh-remote-server-setup
how to connect to a remote server setup

### how to connect to set the remmote connection setup
Get your remote server credential such as (public ip address, name or the image of the server such as (ubuntu, debian).
1. Generate ssh key-pair with the commands "  ssh-keygen -t rsa -b 4096 -C "your_email@example.com for RSA key, or ssh-keygen -t ed25519 -C "your_email@example.com  for ed25519 key".
2. after running the command, the cli will ask some question; i- (enter file in which to save the key --- you can click "enter key"); ii- enter paraphrase (empty for no paraphrase) -- you can click "enter key" also input the paraphrase you want.
3.  navigate to the directory  ~/.ssh/id_rsa for private key and id-rsa.pub for public key
4.  on the remote server move or copy the private key to the ~/.ssh/authorized_keys 
5.  use "ssh -i "the direction of the public key" name or image of the server@ip-address e.g ssh -i ~/.ssh/id_rsa.pub/ ubuntu@52.67.1.6


   [l](https://roadmap.sh/projects/ssh-remote-server-setup)
