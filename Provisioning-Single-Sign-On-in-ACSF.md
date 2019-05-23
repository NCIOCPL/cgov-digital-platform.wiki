1. Create metadata
   * [Create a signing certificate](Single-Sign-On-Deployment#create-the-signing-certificate)
   * [Create a file containing the metadata](#creating-the-metadata-file).
1. Submit a Login Service Request to the [NIH Login Team](https://auth.nih.gov/docs/)
   * [Instructions](https://auth.nih.gov/docs/lsrhelp.pdf)
   * Submit the ticket via [https://myitsm.nih.gov/](https://myitsm.nih.gov/)
   * **IMPORTANT:** Request the "Recommended SP Session Duration” be set to omit the "use assertion validity" flag.
   * Attach the metadata file.
1. Login team does their configuration.
   * **FUTURE** Is there a way for us to verify configuration before the site is provisioned?
1. Provision new site.

## Related
* [Detailed SSO setup/deployment steps](Single-Sign-On-Deployment#create-the-signing-certificate)

## Why does the "Recommended SP Session Duration" need to be set to omit the “use assertion validity”?
* By default, NIH Login sends a `SessionNotOnOrAfter` value as part of the SAML response.
* The SimpleSAMLphp library uses that value to override the maximum session duration.
* This results in the session duration being set to the difference between the instant the authentication occurred (which appears in the `AuthnInstant` value).  This works out to be 30 seconds.

## Creating the metadata file

```

```