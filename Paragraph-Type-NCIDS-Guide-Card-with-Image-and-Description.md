>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Create NCIDS Guide Card with Image and Description Row](https://github.com/NCIOCPL/cgov-digital-platform/issues/3489). This is not part of the system at this time.❗❗

A NCIDS Guide Card with Image and Description component, which includes heading, image, description, and list of links.

NCIDS Guide Card with Image and Description can be placed in the [Cards field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-audience-guide-card-row#cards) on a NCIDS Guide Card with Image and Description Row.

## Properties
- **Display Name:** NCIDS Guide Card with Image and Description
- **Machine-readable Name:** ncids__guide_card_image_description
- **Description:** Feature guide card content on NCIDS Home and Landing Pages. 

## Local Fields

### Heading
* **Field Name:** field_container_heading (_existing field_)
* **Label:** Heading
* **Type:** text plain, string
* **Required:** No
* **Character Limit:** ???
* **Tooltip Text:** Heading for the NCIDS Audience Guide Card.
* **Cardinality:** 1
* **Translatable:** No

### Audience Guide Card Image
* **Field Name:** field_image_audience_guide_card
* **Label:** Audience Guide Card Image
* **Type:** Entity Reference
  * Allows media:image
* **Required**: No
* Rules: This pulls the "audience guide card" crop from the referenced image for display
* Tooltip Text: Displays on NCIDS Audience Guide Card components.
* **Cardinality:** 1
* **Translatable:** Yes

### Guide Card Description
* **Field Name:** field_guide_card_description
* **Label:** Heading
* **Type:** text plain, string
* **Required:** Yes
* **Character Limit:** ???
* **Tooltip Text:** Description for the NCIDS Audience Guide Card.
* **Cardinality:** 1
* **Translatable:** No

### Guide Card Links
  * **Field Name:** field_list_items
  * **Label:** Guide Card Links
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * cgov_internal_link
      * cgov_external_link
      * cgov_media_link
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The links to display on this Audience Guide Card.
  * **Cardinality:** 6
  * **Translatable:** Yes

NOTE: If no override title, pull the card title.

### Form Display

- Heading
- Audience Guide Card Image
- Card Description
- Guide Card Links