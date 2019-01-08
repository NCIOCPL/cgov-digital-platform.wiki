# Items for discussion:
  * For infographics - there are currently glo images slotted to the infographics for the different crops.  How are we going to migrate this?
## Naming
* **Display Name:** Infographic
* **Machine-readable Name:** cgov_infographic

## Description

## Fields
### Common Media Fields
#### Caption
  * **Field Name:** field_caption
  * **Label:** Caption
  * **Type:** [simple wysiwyg](Common-Fields-WYSIWYG#simple)
  * Not required
  * Tooltip Text: Enter image caption [Displays below image]
  * **Cardinality:** 1
  * **Translatable:** Yes

#### Body

### Unique Fields to This Content Type
#### Alt text
  * **Field Name:** field_alt_text
  * **Label:** Image Alt Text
  * **Type:** Text (plain)
  * Not Required (?? – if alt text field is left empty, the image should be rendered with alt="")
  * Tooltip Text: Description of the image to be used by screen readers. Should not be the same as caption. Images that are only decorative should not provide alt text.
  * **Translatable:** Yes

#### Accessible Text Version
  * **Field Name:** field_accessible_version
  * **Label:** Accessible Text Version
  * **Type:** Text (plain)
  * Not Required
  * Max Characters: currently no limit
  * Tooltip Text: Details to supplement alt text. [Used when an alt tag alone is not sufficient to describe a complex chart, diagram, and/or infographic]
  * **Translatable:** Yes

#### The Actual Infographic + Crops (use cropping widget)*
  * Required (upload for infographic image)
  * Article Crop is not required
  * Promotional Crop is required
When an infographic is added to a page, if not article crop was not set, the full infographic would appear.  if an article crop is set, then use the article crop.  

#### Name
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
* The Actual Infographic + Crops (use cropping widget)*
* Name