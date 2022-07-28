## Instructions on how to run the slack-moderation app on local machine
1. The packages that are needed are git, docker, docker-compose and ngrok.
2. Run on console `ngrok http 8000`. On the next steps, you will need to use the url that is next to Forwarding and starts with https (from now on we will refer to this as "[ngrok-url]").
3. Go to https://slack.com and create a new workspace
    1. Create 5 channels named: mod-approved, mod-flagged, mod-inbox, mod-leaderboard and mod-resolved
4. Go to https://api.slack.com/apps click on create a new app. When it asks "Choose how you’d like to configure your app’s scopes and settings." select "From scratch". For the workspace select the one you created before. Then inside the app configuration do the following:
    1. Go to Incoming Webhooks and activate it
    2. Go to Interactivity & Shortcuts, turn on Interactivity. And under Request URL insert https://[your_public_ip]:8000/moderations/slack/response/
      * When you click on any button on the slack messages (for example reject or approve) a post request is sent to this ip. The slack-app receives it and depending on which button was clicked acts upon it. **If it doesn't do that when you press the buttons, you may have to open the 8000 port on your router.**
    3. Go to Slash Commands, create a new command with the following fields:
        * Command: /stats
        * Request URL: [ngrok-url]/moderations/slack/generate-stats/
        * Description: Statistics
    4. Go to OAuth & Permissions
        1. Add a new Redirect URLs with: [ngrok-url]/complete/slack/
        2. Add OAuth Scopes so you have:
            * Under "Bot Token Scopes": channels:history - chat:write - commands - groups:history - im:history - incoming-webhook - mpim:history
            * Under "User Token Scopes": identity.basic - identity.email
        3. Under "OAuth Tokens for Your Workspace", select "Install to Workspace". Select "General" as the channel and click "Allow".
5. Clone this repository (until production is dockerized, base every new branch on the branch named "develop")
6. Create a file named local.py under 'src/moderation/settings/', and add the following with the corresponded 2 API keys (to find the API keys go to "Basic Information" in the slack app configuration):

```
from .development import *
from .secrets import *


SECRET_KEY = '-'

SOCIAL_AUTH_SLACK_KEY = 'Here put the "Client ID" Slack API Key'
SOCIAL_AUTH_SLACK_SECRET = 'Here put the "Client Secret" Slack API Key'
SOCIAL_AUTH_SLACK_SCOPE = ['incoming-webhook', 'chat:write:user', 'chat:write:bot', 'channels:history', 'groups:history', 'mpim:history', 'im:history']
```
7. In the file `src/docker-entrypoint.sh` change the 8th line to `until pg_isready -h ${POSTGRES_HOST} -U ${POSTGRES_USER} -d ${POSTGRES_DB} -p 5433 ; do`
8. Run on console `docker-compose build`
9. Run on console `docker-compose up`
10. Go to `[ngrok-url]/accounts/auth/` (If it asks you to login to an ngrok account, do it and setup your token as the instructions say)
11. Using the button "Add to slack" add the channels 5 channels you created at the start (This connects the slack-moderation app with each channel on your slack).
    * If when you press the button you see an error that says: "Invalid permissions requested. invalid_scope". You will need to modify the current url, removing "%2Cidentity.basic%2Cidentity.email" from the scope parameter and writing "identity.basic%2Cidentity.email" in the user_scope parameter.

        So if your urls is something like this:
`https://cv-testing-workspace.slack.com/oauth?.....&scope=incoming-webhook.....%2Cim%3Ahistory%2Cidentity.basic%2Cidentity.email&user_scope=&redirect_uri=.....`

        You will need to modify it to be something like this:
`https://cv-testing-workspace.slack.com/oauth?.....&scope=incoming-webhook.....%2Cim%3Ahistory&user_scope=identity.basic%2Cidentity.email&redirect_uri=.....`

12. Send requests:

#### A. If you will send the requests to the slack app via the Careervillage webpage, follow this steps:

On the Careervillage app:
        
1. Add to careervillage/settings/base.py: 
    ```
    ENABLE_SLACK_UPDATES = True
    MODERATION_SERVICE_AUTH_PASSWORD = ''
    ```
2. Change in careervillage/settings/notifications.py:
    * `MODERATION_SERVICE_URL = ‘http://<your_local_ip>:8000/’` (example: `MODERATION_SERVICE_URL = 'http://192.168.0.100:8000/'`)

#### B. If you will send the request to the slack app via Postman or something similar, follow the steps on the [[Send manual POST Request to the App]] section, on this documentation.
