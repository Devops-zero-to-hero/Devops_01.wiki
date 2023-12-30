Open a terminal on your local computer.
Generate an SSH key pair if you haven’t already done so by running the command: ssh-keygen. Follow the prompts to create a new key pair, if necessary.
Once the key pair is generated, run the command: ssh-copy-id user@remote_server. Replace user with the username on the remote server and remote_server with the hostname or IP address of the remote server.
You’ll be prompted to enter the password for the remote user account. Once you’ve entered the password, the public key will be added to the authorized_keys file on the remote server, allowing you to authenticate using your private key.
That’s it! You should now be able to log into the remote server without needing to enter a password each time.

For Multiple remote server

#!/bin/bash

# Set the username and the path to the SSH key on the local machine
username=<your_username>
ssh_key_path=<path_to_ssh_key>

# Set the list of remote servers
servers=(
    server1.example.com
    server2.example.com
    server3.example.com
)

# Loop through the servers and copy the SSH key
for server in "${servers[@]}"
do
    echo "Copying SSH key to $server..."
    ssh-copy-id -i $ssh_key_path $username@$server
done
This script defines a list of remote servers, and then loops through each one, copying the SSH key to the server using the ssh-copy-id Command. Replace <your_username> and <path_to_ssh_key> with your own values.

Make sure to save this script to a file (e.g. copy_ssh_key.sh) and make it executable by running chmod +x copy_ssh_key.sh. Then, simply run the script with ./copy_ssh_key.sh to copy the SSH key to all of the servers in the list.

Another way to copy the ssh key to remote servers.

Create list_of_servers file.

vi list_of_servers

username@servername1
username@servername2
username@servername3
Create a file (e.g. copy_ssh_key.sh)

#!/bin/bash 
for server in `cat /home/list_of_servers`; 
do 
echo "Copying SSH key to $server..."
ssh-copy-id -i ~/.ssh/id_rsa.pub $server

done
Make it executable by running chmod +x copy_ssh_key.sh. Then, simply run the script with ./copy_ssh_key.sh to copy the SSH key to all of the servers in the list.

If you liked what you read, 👏 clap for the story and follow!

Happy Learning!