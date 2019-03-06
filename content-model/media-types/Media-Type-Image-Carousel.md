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
* Name (Title?)
* Images
  * **Field Name:** field_carousel_images
  * **Label:** Images
  * **Type:** Entity Reference
    * Allowed types: 
      * Contextual Image
        * Note: Displays using article image style
  * **Required:** Yes
  * **Tooltip Text:** The images to include in the Image Carousel.
  * **Translatable:** yes
  * Cardinality: Unlimited

# Example URLs:
* https://www.cancer.gov/types/skin/moles-fact-sheet
* https://www.cancer.gov/espanol/tipos/piel/hoja-informativa-lunares


## Form Display Order