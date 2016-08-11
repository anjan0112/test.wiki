## ssh remote pc without password

The following steps are used to use ssh without password

1) Generate a new ssh key file using `ssh-keygen -t rsa`. File should be generated in `/home/$user1/.ssh` directory. Do not give any passphrase.

2) Login to $user2 using ssh.

3) Create a file called `authorized_keys` in `/home/$user2/.ssh` directory.

4) Copy the id_rsa.pub key file from `/home/$user1/.ssh` directory and paste in `authorized_keys` in `/home/$user2/.ssh` directory.

5) Next ssh from $user1 to $user2 will not ask for password authentication.

Some Notes:

The following changes might be required depending on the ssh versions.

1) Change the permissions of .ssh to 700

2) Change the permissions of .ssh/authorized_keys to 640