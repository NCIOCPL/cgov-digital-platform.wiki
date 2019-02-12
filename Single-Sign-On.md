The CancerGov digital platform integrates with the NIH single sign on system using [SAML](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language).


* [NIH Login Services](https://auth.nih.gov/docs/)
* [Acquia SSO documentation](https://docs.acquia.com/site-factory/manage/sso/)

## Acquia Support Docs for SimpleSaml
* [Older SimpleSAMLphp configurations do not account for on-demand environments](https://support.acquia.com/hc/en-us/articles/360008830834-Older-SimpleSAMLphp-configurations-do-not-account-for-on-demand-environments)

Setup notes from Forrest Livengood
>  We have some general docs around setting up SimpleSAMLphp for SSO here: https://docs.acquia.com/resource/using-simplesamlphp-acquia-cloud-site/
> 
> One of the most important parts on that page is the snippet you can include or paste into the bottom of the /simplesamlphp/config/config.php file: https://raw.githubusercontent.com/acquia/blt/9.x/scripts/simplesamlphp/acquia_config.php
> 
> That snippet handles the connection to the database on Acquia Cloud. The database is used to store information about the user sessions.
> 
> A partner of ours has a very in-depth writeup of the process here: https://www.chapterthree.com/blog/how-to-configure-simplesamlphp-for-drupal-8-on-acquia

My own notes:

1. `composer require simplesamlphp/simplesamlphp`. (For me, this requires increasing the PHP memory limit.)
2. `composer require drupal/simplesamlphp_auth`

In the `.htaccess` file, there's a group of RewriteCond clauses for denying access to most PHP files. The block starts around line 141, but a good one to search for is `RewriteCond %{REQUEST_URI} !/core/modules/statistics/statistics.php$.`. An additional condition needs to be added to allow access to the `/simplsaml` directory.

```
RewriteCond %{REQUEST_URI} !^/simplesaml
```

Oh look, there's a [Setting up SSO with SimpleSAMLphp](https://blt.readthedocs.io/en/9.x/simplesamlphp-setup/) page in the BLT docs! This looks like it might be some of the missing steps.