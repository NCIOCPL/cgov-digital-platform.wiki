
Documentation surrounding Pipelines can be found at https://docs.acquia.com/acquia-cloud/develop/pipelines/.

# Important Files
* **\<PROJECT_ROOT\>**
  * **acquia**

## Pipeline Specific

## Cloud Hooks

* common
  * post-code-deploy
    * post-code-deploy.sh - 
    * slack.sh - Posts a message to slack noting a deployment has occurred. See server's ~/slack_settings.
  * post-code-update
    * post-code-update.sh - Script run upon git updates 
    * slack.sh - Posts a message to slack noting a deployment has occurred. See server's ~/slack_settings.
* dev

## Notes for now
* To set the version of node you must modify:
  * The `<root>/docker/web/Dockerfile` to install the correct version -- This is for developers.
  * The `<root>/scripts/pipelines/setup_env -- This is for setting up the pipeline
