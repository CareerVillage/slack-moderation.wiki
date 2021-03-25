# Welcome to the slack-moderation wiki!

### Instructions on how to run the slack-moderation app on local machine with the testing slack (cv-testing.slack.com)
1. Download this repository from GitHub.
2. Download and install `Vagrant` and `Virtualbox`.
3. On careervillage app:
   1. Add to careervillage/settings/base.py: 
      * `ENABLE_SLACK_UPDATES = True`
      * `MODERATION_SERVICE_AUTH_PASSWORD = ''`
   2. Change in careervillage/settings/notifications.py:
      * `MODERATION_SERVICE_URL = ‘http://<your_local_ip>:8001/’` (example: http://192.168.0.100:8001/)
         * When you access port 8001 you are accessing port 8000 on your virtual machine. This is specified on Vagrantfile: `master_config.vm.network "forwarded_port", guest: 8000, host: 8001`.
4. Run on console `vagrant up`
   * If you get the following error: There was an error while executing 'VBoxManage', a CLI used by Vagrant. The solution on MAC: go to System Preferences - Security & Privacy - at the bottom if it says that a software was block from loading: click on Allow and restart (https://www.howtogeek.com/wp-content/uploads/2020/02/Security-Privacy-Window.png)
5. To enter the virtual machine via `ssh`: 
   1. On another terminal run `vagrant global-status` 
   2. Run `vagrant ssh <id>` (using the id that you get on last command)
6. Replace the following variables with the API keys: SOCIAL_AUTH_SLACK_KEY, SOCIAL_AUTH_SLACK_SECRET
7. To run django server: 
   1. Run on the ssh terminal `./manage.py runserver 0.0.0.0:8000`
8. Go to `localhost:8001/accounts/auth/`
9. Using the button "Add to slack" add all the channels of cv-testing (This connects the slack-moderation app with each channel on your slack).
10. On the slack app configuration page (https://api.slack.com/apps/A01MPUC4S3S/interactive-messages) change the request URL to `http://<your_public_ip>:8001/moderations/slack/response/`. 
      * When you click on any button on the slack messages (for example reject or approve) a post request is sent to this ip. The slack-app receives it and depending on which button was clicked acts upon it.
      * On this point you may have to open the 8001 port on your router
      * If it's not working at this point you can try to delete the @background(schedule=) on tasks.py


### Instructions on how to deploy changes in slack-moderation
1. Connect through SSH to the server (run `ssh -i {path/to/key} ubuntu@52.91.234.54`)
2. run `sudo su moderation`
3. run `git status` and `git branch` to be sure you are in the branch master and there aren't changes in the server that are not in the repo
4. If the are some changes in server committed in a separate branch and merge it with the new changes to deploy resolving all the possible conflicts
5. run `git pull https://github.com/CareerVillage/slack-moderation.git` (need credentials to pull changes)
6. exit virtual env
7. run `sudo supervisorctl restart all`

Notes: If you need to change the supervisorctl configuration (any file on the path /etc/supervisor) before run step 7 you need to reload the configuration running `sudo supervisorctl reread` and `sudo supervisorctl reload`

### For lack of a better place to put this, I'll put in some instructions for SSL certificate management here:
#### Steps to cycle an SSL certificate:
1. Find out where nginx expects the crt file to be. (look at `/etc/nginx/conf.d/moderation_moderation.conf` which should direct you to /home/moderation/moderation/data/)
2. In that location you have to have the crt file and the key. To cycle those, go to the certificate provider (in our case, namecheap. Instructions below.).
3. Buy a cert.
4. Activate it on their website (which requires getting the CSR from /home/moderation/moderation/data/ and putting that into Namecheap, then proving that you control the domain using one of their methods such as DNS settings or email verification).
5. Namecheap gives a downloadable ZIP file with a new crt for this domains and a bundle of certificates in another folder. You have to create a new crt that copy pastes the domain-specfic crt at the TOP and the bundle below it. That new crt file goes into /home/moderation/moderation/data/ as well (and nginx will look for it there)
6. Reload nginx with `sudo /etc/init.d/nginx reload` (or similar)
7. Verify in browser.
8. Celebrate what you've achieved over the past 2.5 hours. You earned it.