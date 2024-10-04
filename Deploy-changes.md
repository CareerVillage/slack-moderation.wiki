### Instructions on how to deploy changes in slack-moderation

1. Connect through SSH to the server (run `ssh -i {path/to/key} ubuntu@<ip-address>`)
2. `cd slack-moderation/`
3. Run `git status` and `git branch` to be sure you are in the branch master for production and in the develop branch for staging.
4. Restore all not staged changes with: `git restore .`
5. Pull the new changes from master with: `git pull`

6. Run the following commands to make the app use the production files
* For staging and production:
    * `mv docker-compose.pro.yml docker-compose.override.yml`
* For production only:
    * `mv nginx/production/Dockerfile nginx/Dockerfile`
    * `mv nginx/production/nginx.conf nginx/nginx.conf`

6. Make sure
* For staging and production:
    * **.env** and **.envkey** file are created inside **/slack-moderation**
* For production only:
    * **moderation_ssl_key** y **moderation_ssl_crt** are created inside **nginx/data/certs/**

9. On this step we recommend you to stop celery on careervillage so no new content gets send to the moderation app. You can do this by running `docker stop careervillage_celery_worker_1` on the careervillage server
10. Run `docker compose down`
11. Run `docker compose build` (If on this step you get an error of permission denied, run `sudo chmod 666 /var/run/docker.sock`)
12. Run `docker compose up -d`
13. On this step you can start celery again so all the content that got generated during this time gets send. You can do this by running `docker start careervillage_celery_worker_1` on the careervillage server