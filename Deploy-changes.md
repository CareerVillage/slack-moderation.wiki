### Instructions on how to deploy changes in slack-moderation

1. Connect through SSH to the server (run `ssh -i {path/to/key} ubuntu@<ip-address>`)
3. Run `git status` and `git branch` to be sure you are in the branch master
4. Pull the new changes from master
5. On this step we recommend you stop celery on careervillage so no new content gets send to the moderation app. You can do this by running  `docker stop careervillage_celery_worker_1` on the careervillage server 
6. Run `docker-compose down`
7. Run `docker-compose build`
8. Run `docker-compose up -d`
9. On this step you can start celery again so all the content that got generated gets sended. You can do this by running `docker start careervillage_celery_worker_1` on the careervillage server