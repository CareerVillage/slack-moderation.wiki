### Instructions on how to deploy changes in slack-moderation

1. Connect through SSH to the server (run `ssh -i {path/to/key} ubuntu@52.91.234.54`)
2. run `sudo su moderation`
3. run `git status` and `git branch` to be sure you are in the branch master and there aren't changes in the server that are not in the repo
4. If the are some changes in server committed in a separate branch and merge it with the new changes to deploy resolving all the possible conflicts
5. run `git pull https://github.com/CareerVillage/slack-moderation.git` (need credentials to pull changes)
6. exit virtual env
7. run `sudo supervisorctl restart all`

Notes: If you need to change the supervisorctl configuration (any file on the path /etc/supervisor) before run step 7 you need to reload the configuration running `sudo supervisorctl reread` and `sudo supervisorctl reload`