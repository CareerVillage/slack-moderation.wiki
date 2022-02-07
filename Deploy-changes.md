### Instructions on how to deploy changes in slack-moderation

1. Connect through SSH to the server (run `ssh -i {path/to/key} ubuntu@<ip-address>`)
3. Run `git status` and `git branch` to be sure you are in the branch master
4. Restore all not staged changes with: `git restore .`
5. Pull the new changes from master
6. Run `mv docker-compose.pro.yml docker-compose.override.yml`
7. Run `mv Dockerfile.prod Dockerfile`
8. Run `mv nginx/production/Dockerfile nginx/Dockerfile`
9. Run `mv nginx/production/nginx.conf nginx/nginx.con`f
10. Make sure .env and .envkey file are created inside /slack-moderation
11. Make sure moderation_ssl_key y moderation_ssl_crt are created inside nginx/data/certs/
12. Make sure .htpasswd is created inside nginx/data/
13. On this step we recommend you stop celery on careervillage so no new content gets send to the moderation app. You can do this by running  `docker stop careervillage_celery_worker_1` on the careervillage server
14. Run `docker-compose down`
15. Run `docker-compose build`
16. Run `docker-compose up -d`
17. On this step you can start celery again so all the content that got generated gets sended. You can do this by running `docker start careervillage_celery_worker_1` on the careervillage server