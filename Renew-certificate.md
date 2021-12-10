Steps:

ssh -i <key> ubuntu@slack.moderation.com
sudo su
cd /home/moderation/moderation/data
openssl req -out slack-moderation.csr -key moderation_ssl_key -new
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:California
Locality Name (eg, city) []:Palo Alto
Organization Name (eg, company) [Internet Widgits Pty Ltd]:CareerVillage.org
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:slack-moderation.com
Email Address []:jared@careervillage.org 
send csr contents to Jared for signing
Once the crt and ca_bundle are available:
combine crt and ca_bundle contents (no new line at the end of file) into moderation_ssl_crt using cat or vim.
sudo service nginx restart.