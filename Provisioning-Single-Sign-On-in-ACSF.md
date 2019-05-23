_This needs to be fleshed out._

1. Create metadata
   * By hand for now from a template.
   * Is everything other than the certificate just based on the hostname?
1. Submit a Login Service Request to the [NIH Login Team](https://auth.nih.gov/docs/)
   * [Instructions](https://auth.nih.gov/docs/lsrhelp.pdf)
   * Submit the ticket via [https://myitsm.nih.gov/](https://myitsm.nih.gov/)
   * **IMPORTANT:** Request the "Recommended SP Session Duration” be set to omit the “use assertion validity” flag.
   * Attach the metadata.
1. Login team does their configuration.
   * **FUTURE** Is there a way for us to verify configuration before the site is provisioned?
1. Add the new entry to `authsources.php`.
   * New entity ID, etc.
1. Provision new site.


## Why does the "Recommended SP Session Duration” need to be set to omit the “use assertion validity”?
* By default, NIH Login sends a `SessionNotOnOrAfter` value as part of the SAML response.
* The SimpleSAMLphp library uses that value to override the maximum session duration.
* This results in the session duration being set to the difference between the instant the authentication occurred (which appears in the `AuthnInstant` value).  This works out to be 30 seconds.

## Related

* [Need a way to dynamically load authsources.php](https://github.com/NCIOCPL/cgov-digital-platform/issues/1495)