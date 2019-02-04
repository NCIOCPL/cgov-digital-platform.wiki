
1. Follow the instructions for adding local fields
   * UNLESS otherwise noted, there should be at least a field_image_promotional in the list. If not, then ask REQ team.
1. All content types should have the following Entity View Displays:
   * **Full** -- This is for the full page. Add those fields that will be displayed on the entire page.
   * **Featured Card** - This is for a feature card it should have all of the fields (incl. images) that will be displayed on the items. An example list is below, but your content type may have more structured data requiring additional/different fields:
     * Promotional Image
       * Rendered entity, rendered as `Image Crop: Featured`
     * Article Image
       * Rendered entity, rendered as `Image Crop: Featured`
     * Card Title
     * Short Title
     * Feature Card Description
   * **Featured Card Image** - This is for a feature card when it is used on a home/landing page. It is just for rendering the image within special templates:
     * Promotional Image
       * Rendered entity, rendered as `Image Crop: Featured`
     * Article Image
       * Rendered entity, rendered as `Image Crop: Featured`
   * **Thumbnail Card** - This is for a thumbnail cards it should have all of the fields (incl. images) that will be displayed on the items. An example list is below, but your content type may have more structured data requiring additional/different fields:
     * Promotional Image
       * Rendered entity, rendered as `Image Crop: Thumbnail`
     * Article Image
       * Rendered entity, rendered as `Image Crop: Thumbnail`
     * Card Title
     * Short Title
     * Listing Description
     * Meta Description
   * **Thumbnail Card Image** - This is for a thumbnail card when it is used on a home/landing page. It is just for rendering the image within special templates:
     * Promotional Image
       * Rendered entity, rendered as `Image Crop: Thumbnail`
     * Article Image
       * Rendered entity, rendered as `Image Crop: Thumbnail`


   * TO BE CONTINUED... (Thumbnail, Teaser?, RSS??)
1. UNLESS EXPLICITLY noted, no labels should display. Never. Never ever ever. We usually control these on the front-end through templates, and usually because they do not match our front-end display label. Other times, well, they look pretty stupid.

## How To Create A Content Type

1. Bring up your Docker stack, install Drupal, etc.
1. Export the baseline configuration `drupal config:export --directory="../files-private/baseline-config" --remove-uuid --remove-config-hash`
1. Create the content type in the UI
1. Delete the default `Body` field.
1. Export the new configuration `drupal config:export --directory="../files-private/feature-config" --remove-uuid --remove-config-hash`
1. Compare `baseline-config` and `feature-config` directories. These are the configuration changes you need for the new content type.
1. Create the module for the new content type (all content types are modules)
   1. Create the new module directory (e.g. cgov_cancer_center) in `docroot/profiles/custom/cgov_site/modules/custom/`
   1. In this directory
      * Create the module's info file (e.g. `cgov_cancer_center.info.yml`). This may be created by copying from a smilar content type.
      * If needed, create the module install hook (e.g. `cgov_cancer_center.install`).
      * (Optional) Create the module file (e.g. `cgov_cancer_center.module`).
      * Create a README.md explaining the module's high-level purpose and listing any dependencies.
   1. Place the module's configuration files (most of the files from the comparison step) in the `config/install` directory under the module directory.
1. Add the content type’s machine name to the site’s module install list. (e.g. `docroot/profiles/custom/cgov_site/cgov_site.info.yml`)
1. Reinstall Drupal.
   1. `docker-compose exec web bash`
   1. `blt drupal:install --no-interaction`
   1. `blt drupal:toggle:modules`
1. Export the configuration again:  `drupal config:export --directory="../files-private/test-config" --remove-uuid --remove-config-hash`
1. Compare the `test-config` directory to the `feature-config` directory to verify that all expected changes are present.