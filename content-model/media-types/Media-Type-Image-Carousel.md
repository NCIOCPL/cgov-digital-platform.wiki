For phase 1 of the migration - this is being implemented as a custom block

## Naming
* **Display Name:** Image Carousel
* **Machine-readable Name:** cgov_image_carousel

## Description
A collection of graphics (images) that can be added to a page for users to rotate through.

### Additional Behaviors
* Example: https://www.cancer.gov/types/skin/moles-fact-sheet
* Displays article crop of the image 
* Display caption associated with the image. If no caption, leave blank.
* Display photo credit associated with image. If no credit, leave blank.

## Fields
* [Name](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#Page-Title) - in the common fields listing, this is referred to as Page Title (the H1). For media entities, Drupal calls this the 'Name' field and does not allow you to override the label unlike node.
* Carousel Title
  * **Field Name:** field_carousel_image_title
  * **Label:** Image Carousel Title
  * **Type:** Text (plain)
  * **Required:** No
  * **Tooltip Text:** Optional title to display above the image carousel on the front end.
  * **Translatable:** yes
  * Cardinality: Unlimited
* Images
  * **Field Name:** field_carousel_images
  * **Label:** Images
  * **Type:** Entity Reference
    * Allowed types: 
      * Image
        * Note: Displays using article image style
      * Contextual Image
        * Note: Displays using article image style
  * **Required:** Yes
  * **Tooltip Text:** Select the images to include in the Image Carousel.
  * **Translatable:** yes
  * Cardinality: Unlimited

# Example URLs:
* https://www.cancer.gov/types/skin/moles-fact-sheet
* https://www.cancer.gov/espanol/tipos/piel/hoja-informativa-lunares

# Display Rules

## Form Display Order
* Name
* Carousel Title
* Images