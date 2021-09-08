### Instructions on how to run the slack-moderation app on local machine with the testing slack (cv-testing.slack.com)
1. The packages that are needed are git, docker, docker-compose.
2. Clone this repository
3. On careervillage app:
   1. Add to careervillage/settings/base.py: 
      * `ENABLE_SLACK_UPDATES = True`
      * `MODERATION_SERVICE_AUTH_PASSWORD = ''`
   2. Change in careervillage/settings/notifications.py:
      * `MODERATION_SERVICE_URL = ‘http://<your_local_ip>:8000/’` (example: http://192.168.0.100:8000/)
4. Add at the end of the file `src/moderation/settings/local.py` the following variables with their corresponded API keys: SOCIAL_AUTH_SLACK_KEY, SOCIAL_AUTH_SLACK_SECRET
5. Run on console `docker-compose build`
6. Run on console `docker-compose up`
7. Go to `localhost:8000/accounts/auth/`
8. Using the button "Add to slack" add all the channels of cv-testing (This connects the slack-moderation app with each channel on your slack).
9. On the slack app configuration page (https://api.slack.com/apps/A01MPUC4S3S/interactive-messages) change the request URL to `http://<your_public_ip>:8000/moderations/slack/response/`. 
      * When you click on any button on the slack messages (for example reject or approve) a post request is sent to this ip. The slack-app receives it and depending on which button was clicked acts upon it.
      * **On this point you may have to open the 8000 port on your router**