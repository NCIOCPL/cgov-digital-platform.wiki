What types of redirects do we need? 
* Everything is a 301 redirect.
* Promo URL is needed - Advanced Editors only have access to this

Also the order of precedence (currently its page on site, file on site, redirect map and then promo URL).
* This means that if you Archive a page, you need to change the URL (add `-old` to the pretty URL) first, archive the page, then create the new redirect.  

### Adding a Redirect Directly in Drupal 
* Manually create redirect(s) in the system. This is best for adding a small number of redirects. 
* Once published, the redirect should work immediately (note there's an outstanding bug ([#2745](https://github.com/NCIOCPL/cgov-digital-platform/issues/2745)) for redirects not working because 404s are cached)
1. If you are archiving a page (rather than deleting it from the CMS), you first need to change the URL before you archive the page and create the new redirect (see order of precedence note above)
1. Under Configuration > Search and metadata > URL redirects > Add redirect
1. '**Path**' 
    * Must be a node within the CMS
    * Enter the path of the URL starting after `www.cancer.gov/` for English and after `www.cancer.gov/espanol/` for Spanish (i.e., do not include `espanol` in the path here for Spanish redirects)
    * Do not include forward slash [ / ] when entering the path in this field
1. '**To**' 
   * If a page within the CMS is moved to another section of the site, begin typing the Page Title in this field and select it from the dropdown 
   * If the content has a translation, either the English or the Spanish title may appear, depending on if you have come into the CMS from an English or Spanish page (and see `www-cms.cancer.gov/espanol/admin`...). You can select whichever appears - the language dropdown is what will determine the redirect. 
   * If you need to redirect to a page not on Cancer.gov (i.e., an external URL), enter the full URL in this field, starting with _https://_
1. Keep as 301 permanent redirect
1. Select the language for your redirect from the dropdown

### Redirect Import Manager
* Use this when you have many redirects, too many to manually enter one by one. These redirects do not begin working right away; they take a bit of time to redirect (one-a few hours) 
* Under Configuration > Search and metadata > URL redirects > CGov Redirect Manager
* You will need to put all your redirects in a .csv file for this bulk upload. The file should be formatted as follows:
  * Two columns: From URL, To URL. 
    * DO NOT include a header row. 
  * From URLs should be relative
  * To URLs can be relative or absolute
* Relative URLs: enter the path starting after `www.cancer.gov`. In the CSV file, include the forward slash [ / ]. Spanish URLs should include `/espanol/`
  * English: `/foo,/bar` (_cancer.gov/foo_ will redirect to _cancer.gov/bar_)
  * Spanish: `/espanol/foo,/espanol/bar` (_cancer.gov/espanol/foo_ will redirect to _cancer.gov/espanol/bar_)

### Troubleshooting
There is a known issue [(#3248)](https://github.com/NCIOCPL/cgov-digital-platform/issues/3248) where redirects fail because a page still exists at the old URL, but in the "Archived" state. To work around this, edit the page, change its pretty-url field to end with `-old`, and move it back to the "Archived" state.

To find the page, go the URL which is failing to redirect and change the browser's address field to the CMS URL.  (i.e. If `www.cancer.gov/old-url` is failing to redirect, go to that page and change the address field to `www-cms.cancer.gov/old-url`.) This will reveal the existing page.