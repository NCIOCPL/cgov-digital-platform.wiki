## Naming
* **Display Name:** Image
* **Machine-readable Name:** cgov_image

## Description
Image media type that includes appropriate crops for use on the page, in feature cards, and social media sharing.

### Common Media Fields
* Caption 
* Original Source

### Unique Fields to This Content Type
* Alt text
* Credit
* Accessible Text Version
* The Actual Image + Crops (use cropping widget)
* Title
  * Image name in system 
  * **Field Name:** *This should be the Entity(node, media) Title*
  * **Label:** Image Name 
  * **Type:** *This should be the Entity(node, media) Title*
  * **Required:** Yes
  * **Max characters:** 255
  * **Tooltip Text:** This is the name of the image, to be displayed in the system.
  * **Cardinality:** 1
  * **Translatable:** Yes 

### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.

