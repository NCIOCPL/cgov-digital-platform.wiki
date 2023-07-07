>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Create NCIDS Guide Card with Image and Description](https://github.com/NCIOCPL/cgov-digital-platform/issues/3743). This is not part of the system at this time.❗❗

A NCIDS Guide Card with Image and Description component, which includes heading, image, description, and list of [Link Buttons](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Link-Button).

NCIDS Guide Card with Image and Description can be placed in the [Cards field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-2-Guide-Card-Row#cards) on a NCIDS Guide Card with Image and Description Row.

## Properties
- **Display Name:** NCIDS Guide Card with Image and Description
- **Machine-readable Name:** ncids_guide_card_image_description
- **Description:** Feature guide card content with an image and description on NCIDS Home and Landing Pages. 

## Local Fields

### Heading
* **Field Name:** field_container_heading (_existing field_)
* **Label:** Heading
* **Type:** text plain, string
* **Required:** Yes
* **Character Limit:** ???
* **Tooltip Text:** Displays above the guide card. Used to concisely describe the featured content.
* **Cardinality:** 1
* **Translatable:** No

### Image
* **Field Name:** field_image_guide_card
* **Label:** Image
* **Type:** Media upload
  * Allows media:image
* **Required**: No
* **Tooltip Text:** Displays below the heading and above the description. Keep 16:9 aspect ratio.
* **Cardinality:** 1
* **Translatable:** Yes

### Card Description
* **Field Name:** field_guide_card_description
* **Label:** Heading
* **Type:** text plain, string
* **Required:** Yes
* **Character Limit:** ???
* **Tooltip Text:** Displays below image. Should provide context for the card's feature button links.
* **Cardinality:** 1
* **Translatable:** No

### Links
  * **Field Name:** field_link_buttons
  * **Label:** Links for Guide Card Buttons
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * [ncids_link_button_internal](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-link-button#link-button-internal)
      * [ncids_link_button_external](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-link-button#link-button-external)
  * **Required:** Yes
  * **Max characters:** N/A
  * **Tooltip Text:** The link buttons to display. Minimum of two, maximum of 6.
  * **Cardinality:** 6
  * **Translatable:** Yes

### Form Display

- Heading
- Image
- Card Description
- Links