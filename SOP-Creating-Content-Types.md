
1. Follow the instructions for adding local fields
   * UNLESS otherwise noted, there should be at least a field_image_promotional in the list. If not, then ask REQ team.
1. All content types should have the following Entity View Displays:
   * Full -- This is for the full page
   * Featured Card - This is for a feature card it should have all of the fields (incl. images) that will be displayed on the items. An example list is below, but your content type may have more structured data requiring additional/different fields:
     * Promotional Image
       * Rendered entity, rendered as `Image Crop: Featured`
     * Article Image
       * Rendered entity, rendered as `Image Crop: Featured`
     * Card Title
     * Short Title
     * Feature Card Description
   * TO BE CONTINUED... (Thumbnail, Teaser?, RSS??)
1. UNLESS EXPLICITLY noted, no labels should display. Never. Never ever ever. We usually control these on the front-end through templates, and usually because they do not match our front-end display label. Other times, well, they look pretty stupid.

## How To Create A Content Type

1. Bring up your Docker stack, install Drupal, etc.
2. Export the baseline configuration `drupal config:export --directory="../files-private/baseline-config" --remove-uuid --remove-config-hash`
3. Create the content type in the UI
4. Delete the default `Body` field.
5. Export the new configuration `drupal config:export --directory="../files-private/feature-config" --remove-uuid --remove-config-hash`
6. Add the content type’s machine name to the site’s module install list. (e.g. `docroot/profiles/custom/cgov_site/cgov_site.info.yml`)