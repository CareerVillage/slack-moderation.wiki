### Steps to create a one-time backup of the Database
1. Enter to the moderation EC2 instance via SSH
2. Run `sudo -u postgres pg_dump -d <database_name> -U <database_user> > ./<name_of_file>.sql` to create the backup file
3. Exit the SSH connection
4. Now you can copy the backup file to your computer, for example using scp. Example: `scp -i <ssh_key_name> ubuntu@<EC2 IP address>:/home/ubuntu/<name_of_file> <name_of_file>`
5. Finally you should store the file somewhere safe, for example now it's stored in a S3 on AWS.