Welcome to the slack-moderation wiki!

For lack of a better place to put this, I'll put in some instructions for SSL certificate management here:
## Steps to cycle an SSL certificate:
1. Find out where nginx expects the crt file to be. (look at `/etc/nginx/conf.d/moderation_moderation.conf` which should direct you to /home/moderation/moderation/data/)
2. In that location you have to have the crt file and the key. To cycle those, go to the certificate provider (in our case, namecheap. Instructions below.).
3. Buy a cert.
4. Activate it on their website (which requires getting the CSR from /home/moderation/moderation/data/ and putting that into Namecheap, then proving that you control the domain using one of their methods such as DNS settings or email verification).
5. Namecheap gives a downloadable ZIP file with a new crt for this domains and a bundle of certificates in another folder. You have to create a new crt that copy pastes the domain-specfic crt at the TOP and the bundle below it. That new crt file goes into /home/moderation/moderation/data/ as well (and nginx will look for it there)
6. Reload nginx with `sudo /etc/init.d/nginx reload` (or similar)
7. Verify in browser.
8. Celebrate what you've achieved over the past 2.5 hours. You earned it.