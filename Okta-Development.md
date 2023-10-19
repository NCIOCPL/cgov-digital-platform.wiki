## On Local Development

We use Okta to provide the Identity Provider (IDP) for our Single Sign-On (SSO) setup. If you need to mess with the SSO setup (module `cgov_saml_auth_config`) locally, here are the steps to do so.

These will change in the future to be easier, but for now...

- Perform the normal local development setup instructions
- Choose one of the lower tier environments that you want to impersonate with your local environment
- Update your `/etc/hosts` to point that hostname to `127.0.0.1` (localhost)
- Flush your DNS 
- SSH into the environment in question and navigate to the `/mnt/files/<sitegroup>.<environment>` folder
- You will need to download the `saml` folder in that and place it at `/var/saml/` in your local web container
- In your web browser navigate to the `https://` URL of the tier that you chose
- Because of HSTS you will likely get a certificate warning with no bypass available. In a Chrome-based browser you can type (literally just start typing, there's no box to enter into) the phrase `thisisunsafe` and it will let you pass

You should now be looking at the homepage of your local development environment but served under the hostname that you chose. You can navigate to `/saml/login` and you should be forwarded to Okta.

### To Do:
- Set up a new Okta tier for `www.devbox`
- Distribute the Okta IDP information for that configuration (so we're not impersonating one of our tiers)
- Add `www-cms.devbox` to the list of hostnames for docker so 

## SAML Convert Script

Okta will give you an XML metadata file of IDP information. To avoid parsing XML everytime Drupal bootstraps, we extract some information out of that and put it into a PHP file. To make this easier to do, there is a utility script at `/scripts/utility/saml_convert.php` which will extract the necessary fields and create a PHP file to include.

On the server in question (or on your localhost), do the following:
- Place the Okta XML file as `okta.xml` in the `saml` folder under `/mnt/files/<sitegroup>.<environment>/` or `/var/` on localhost
- Execute `php /path/to/saml_convert.php`
- It should create a matching `okta.php` file in that folder