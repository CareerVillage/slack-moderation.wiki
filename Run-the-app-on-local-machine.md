## Instructions on how to run the slack-moderation app on local machine
1. The packages that are needed are git, docker, docker-compose and ngrok.
2. Run on console `ngrok http 8000`. On the next steps, you will need to use the url that is next to Forwarding and starts with https (from now on we will refer to this as "[ngrok-url]").
3. For a workspace use "CareerVillage Testing", which uses the slack app named "Moderation_test".
4. Go to https://api.slack.com/apps select the "Moderation_test" app. Go to Interactivity & Shortcuts and under Request URL insert https://[ngrok-url]/moderations/slack/response/
      * When you click on any button on the slack messages (for example reject or approve) a post request is sent to this ip. The slack-app receives it and depending on which button was clicked acts upon it. **If it doesn't do that when you press the buttons, you may have to open the 8000 port on your router.**
5. Clone this repository
6. We use Infisical to share secrets.
Create a .env file in the root folder and populate it with the following values:

```
INFISICAL_CLIENT_ID=
INFISICAL_SECRET_KEY=
INFISICAL_PROJECT_ID=
INFISICAL_ENVIRONMENT_SLUG=development
```

The first 2 will be provided by a developper with admin access to Infisical. The 3rd one can also be provided like the first 2 or you can go to [app.infisical.com](http://app.infisical.com/), select the Q&A project, select “Project Settings” at the left and then click the “Copy Project ID” button.

7. Go to `/src/moderation/settings/base.py` and change the `CV_BASE_URL` variable inside `if ENVIRONMENT == "DEVELOPMENT"`, to match your router local ip + `:8080`
8. Run on console `docker compose build`
9. Run on console `docker compose up`
10. Send requests:

#### A. If you will send the requests to the slack app via the Careervillage webpage, follow this steps:

On the Careervillage app:
        
1. Go to `/app/careervillage/settings/settings_env.py` and modify the variable `MODERATION_SERVICE_URL` inside the `if ENVIRONMENT == 'development'` to match your router local ip + `:8000`.
2. In the same `settings_env.py` set the variable `ENABLE_SLACK_UPDATES` to `True`.

#### B. If you will send the request to the slack app via Postman or something similar, follow the steps on the [[Send manual POST Request to the App]] section, on this documentation.
