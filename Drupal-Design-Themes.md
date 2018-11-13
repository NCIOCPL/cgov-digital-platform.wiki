Theme Design

* cgov_common - Theme common to all CancerGov Digital Platform sites
  * *dist* - The build process places the built css & js files into this folder for use in library configuration. This directory is untracked by source control. 
  * **src** - Pre-built files. This should be removed from the final deployment artifact. (So if you need anything from here, it better get placed in *dist*. 
    * **main** - Top-level publishable CSS and JS files. These are the "entry points" defined in the webpack config.
      * **article** - The Article content type.
        * `article.js` - 
        * `article.scss` - 
    * **modules** - Reusable & shared modules
        * **accordion** - Accordion module
          * `_accordion.scss`
          * `accordion.js`
  * templates 
  * `cgov_common.info.yml` -
 
* cgov_www
 