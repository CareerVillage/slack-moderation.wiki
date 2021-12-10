### Steps to cycle an SSL certificate:
1. Find out where nginx expects the crt file to be. (look at `/etc/nginx/conf.d/moderation_moderation.conf` which should direct you to /home/moderation/moderation/data/)
2. In that location you have to have the crt file and the key. To cycle those, go to the certificate provider (in our case, namecheap. Instructions below.).
3. Buy a cert.
4. Activate it on their website (which requires getting the CSR from /home/moderation/moderation/data/ and putting that into Namecheap, then proving that you control the domain using one of their methods such as DNS settings or email verification).
5. Namecheap gives a downloadable ZIP file with a new crt for this domains and a bundle of certificates in another folder. You have to create a new crt that copy pastes the domain-specfic crt at the TOP and the bundle below it. That new crt file goes into /home/moderation/moderation/data/ as well (and nginx will look for it there)
6. Reload nginx with `sudo /etc/init.d/nginx reload` (or similar)
7. Verify in browser.
8. Celebrate what you've achieved over the past 2.5 hours. You earned it.

### Renewing a the certificate

Steps:

1. ssh -i <key> ubuntu@slack.moderation.com
2. sudo su
3. cd /home/moderation/moderation/data
4. openssl req -out slack-moderation.csr -key moderation_ssl_key -new
`You are about to be asked to enter information that will be incorporated`
`into your certificate request.`
`What you are about to enter is what is called a Distinguished Name or a DN.`
`There are quite a few fields but you can leave some blank`
`For some fields there will be a default value,`
`If you enter '.', the field will be left blank.`
`-----`
`Country Name (2 letter code) [AU]:US`
`State or Province Name (full name) [Some-State]:California`
`Locality Name (eg, city) []:Palo Alto`
`Organization Name (eg, company) [Internet Widgits Pty Ltd]:CareerVillage.org`
`Organizational Unit Name (eg, section) []:`
`Common Name (e.g. server FQDN or YOUR name) []:slack-moderation.com`
`Email Address []:jared@careervillage.org `
5. send csr contents to Jared for signing
6. Once the crt and ca_bundle are available: combine crt and ca_bundle contents (no new line at the end of file) into moderation_ssl_crt using cat or vim.
7. sudo service nginx restart.