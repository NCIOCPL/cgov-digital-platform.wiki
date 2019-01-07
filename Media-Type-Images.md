## Discussion
What do we do about folder paths of images when we move them to the new system?

## Naming
* **Display Name:** Image
* **Machine-readable Name:** cgov_image

## Description
Image media type that includes appropriate crops for use on the page, in feature cards, and social media sharing.

### Common Media Fields
#### Caption
  * **Field Name:** field_caption
  * **Label:** Caption
  * **Type:** [simple wysiwyg](Common-Fields-WYSIWYG#simple)
  * Not required
  * Tooltip Text: Enter image caption [Displays below image]
  * **Cardinality:** 1
  * **Translatable:** Yes

#### Original Source
  * **Field Name:** field_original_source
  * **Label:** Original Source
  * **Type:** Text (plain)
  * Not required
  * Max Characters: 250
  * Tooltip Text: Used to provide a source for the content, such as VOL id or link from external site. [Does not display on front-end]
  * **Cardinality:** 1
  * **Translatable:** Yes?? (if Spanish is using same image, wouldn't the source be the same?)

### Unique Fields to This Content Type
#### Alt text
  * **Field Name:** field_alt_text
  * **Label:** Image Alt Text
  * **Type:** Text (plain)
  * Not Required (?? – if alt text field is left empty, the image should be rendered with alt="")
  * Tooltip Text: Description of the image to be used by screen readers. Should not be the same as caption. Images that are only decorative should not provide alt text.
  * **Translatable:** Yes

#### Credit
  * **Field Name:** field_credit
  * **Label:** Photo Credit
  * **Type:** Text (plain)
  * Not Required (not currently required but should this be?)
  * Max Characters: 250
  * Tooltip Text: Enter full name of photographer or copyright owner, such as Jane Doe, Getty Images, or iStock.
  * **Translatable:** Yes

#### Accessible Text Version
  * **Field Name:** field_accessible_version
  * **Label:** Accessible Text Version
  * **Type:** Text (plain)
  * Not Required
  * Max Characters: currently no limit
  * Tooltip Text: Details to supplement alt text. [Used when an alt tag alone is not sufficient to describe a complex chart, diagram, and/or infographic]
  * **Translatable:** Yes

#### The Actual Image + Crops (use cropping widget)*
  * Required

#### Title
Image name in system 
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

