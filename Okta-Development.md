## On Local Development

We use Okta to provide the Identity Provider (IDP) for our Single Sign-On (SSO) setup. If you need to mess with the SSO setup (module `cgov_saml_auth_config`) locally, here are the steps to do so.

These will change in the future to be easier, but for now...

- Perform the normal local development setup instructions
- Choose one of the lower tier environments that you want to impersonate with your local environment
- Download the `saml.zip` from the Microsoft Teams site sensitive scripts folder
- Run `unzip saml.zip` to create a `saml` folder
- Get your `web-1` container ID from Docker Desktop
- Run `docker cp /path/to/saml <container-id>:/var/` to copy the folder into your docker container
- In your web browser navigate to [www-cms.devbox](http://www-cms.devbox) and you should be forced to log in via SAML
- Because of HSTS you may get a certificate warning with no bypass available. In a Chrome-based browser you can type (literally just start typing, there's no box to enter into) the phrase `thisisunsafe` and it will let you pass

## SAML Convert Script

Okta will give you an XML metadata file of IDP information. To avoid parsing XML every time Drupal bootstraps, we extract some information out of that and put it into a PHP file. To make this easier to do, there is a utility script at `/scripts/utility/saml_convert.php` which will extract the necessary fields and create a PHP file to include.

On the server in question (or on your localhost), do the following:
- Place the Okta XML file as `<subdomain>.xml` in the `saml` folder under `/mnt/files/<sitegroup>.<environment>/` or `/var/` on localhost
- Execute `php /path/to/saml_convert.php <subdomain>`
- It should create a matching `<subdomain>.php` file in that folder

Note, if you need to recreate the local [www-cms.devbox](https://www-cms.devbox) file you can add a second argument to override the domain: 'php saml_convert.php www-cms devbox'