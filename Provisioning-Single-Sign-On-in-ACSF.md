_This needs to be fleshed out._

1. Create metadata
   * By hand for now from a template.
   * Is everything other than the certificate just based on the hostname?
1. Send metadata to the [NIH Login Team](https://auth.nih.gov/docs/)
1. Login team does their configuration.
   * **FUTURE** Is there a way for us to verify configuration before the site is provisioned?
1. Add the new entry to `authsources.php`.
   * New entity ID, etc.
1. Provision new site.

## Related

* [Need a way to dynamically load authsources.php](https://github.com/NCIOCPL/cgov-digital-platform/issues/1495)