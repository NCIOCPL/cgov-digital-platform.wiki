
Documentation surrounding Pipelines can be found at https://docs.acquia.com/acquia-cloud/develop/pipelines/.

# Important Files

## Project Code
```
  some
  ├── common    - contains hooks that will be executed for _all_ environments.
  ├── dev       - contains hooks that will be executed for _dev_ environment.
  ├── prod      - contains hooks that will be executed for _prod_ environment.
  └── test      - contains hooks that will be executed for _test_ environment.
```
**\<PROJECT_ROOT\>**
  * **blt** - The BLT configuration folder. This matters because some of the pipelines commands use BLT to perform tasks.
    * *blt.yml* - The main BLT configuration file.
  * **hooks** - The folder that contains the Acquia Cloud Hooks. These fire off upon various activities that occur in the cloud. (e.g. Post Code Deployments). FYI, from the docs, it appears that this folder must be named `hooks` and at the root of the project.
    * **common** - These hooks fire on every environment
      * **post-code-deploy** - The hooks that fire when code has been deployed to the server. (Through a `pipelines-deploy` command, a drag-and-drop through the UI, or code switch in the UI)
        * *post-code-deploy.sh* 
    * ***\<ENV\>*** - Each Acquia Cloud environment can specify their own hooks. You make a folder name for the environment. (*I THINK*)
    * **dev** - These hooks fire on the dev environment.
      * 
  * **factory-hooks** - ACSF hooks. This does not exist at this moment.
  * *acquia-pipelines.yml* - The pipelines configuration file. 

## Application User Home Directory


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
