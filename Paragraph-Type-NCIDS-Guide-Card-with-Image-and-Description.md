>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Create NCIDS 2 Guide Card Row](https://github.com/NCIOCPL/cgov-digital-platform/issues/3489). This is not part of the system at this time.❗❗

A NCIDS Guide Card with Image and Description component, which includes heading, image, description, and list of links.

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
* **Required:** No
* **Character Limit:** ???
* **Tooltip Text:** Heading for the NCIDS Guide Card with Image and Description.
* **Cardinality:** 1
* **Translatable:** No

### Image
* **Field Name:** field_image_guide_card
* **Label:** Image
* **Type:** Media upload
  * Allows media:image
* **Required**: No
* **Tooltip Text:** Displays on NCIDS Guide Card with Image and Description.
* **Cardinality:** 1
* **Translatable:** Yes

### Card Description
* **Field Name:** field_guide_card_description
* **Label:** Heading
* **Type:** text plain, string
* **Required:** Yes
* **Character Limit:** ???
* **Tooltip Text:** Description for the NCIDS Guide Card with Image and Description.
* **Cardinality:** 1
* **Translatable:** No

### Links
  * **Field Name:** field_list_items
  * **Label:** Links
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * [cgov_internal_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#internal-link)
      * [cgov_external_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#external-link)
      * [cgov_media_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#media-link)
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The links to display on this Guide Card with Image and Description.
  * **Cardinality:** 6
  * **Translatable:** Yes

NOTE: If no override title, pull the card title.

### Form Display

- Heading
- Image
- Card Description
- Links