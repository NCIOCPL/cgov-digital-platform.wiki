# Items for discussion:
  * For infographics - there are currently glo images slotted to the infographics for the different crops.  How are we going to migrate this?
## Naming
* **Display Name:** Infographic
* **Machine-readable Name:** cgov_infographic

## Description

## Fields
### Common Media Fields
* [Promotional Image](Common-Fields#promotional-image)
* [Caption](Media-Type-Images#caption)
* [Body](Common-Fields#body)
* [Alt Text](Media-Type-Images#alt-text)
* [Accessible Text Version](Media-Type-Images#accessible-text-version)

### Unique Fields to This Content Type
#### The Actual Infographic*
  * Required 

#### Name*
Infographic name in system 
  * **Field Name:** *This should be the Entity(node, media) Title*
  * **Label:** Name 
  * **Type:** *This should be the Entity(node, media) Title*
  * **Required:** Yes
  * **Max characters:** 255
  * **Tooltip Text:** This is the name of the image, to be displayed in the system.
  * **Cardinality:** 1
  * **Translatable:** Yes 

### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.

## Form Display Order (Lindsay Still to Determine Order)
* Caption
* Body
* Alt text
* Accessible Text Version
* The Actual Infographic + Crops (use cropping widget)
* Name
* Promotional Image