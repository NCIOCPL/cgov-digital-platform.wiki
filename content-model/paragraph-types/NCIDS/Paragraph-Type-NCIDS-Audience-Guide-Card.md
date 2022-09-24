>**_NOTE:_** ❗❗This is a proposed change to be implemented in https://github.com/NCIOCPL/cgov-digital-platform/issues/XXX. This is not part of the system at this time.❗❗

NCIDS Audience Guide Card can be used within NCIDS Audience Guide Card Rows.

## Properties
- **Display Name:** NCIDS Audience Guide Card
- **Machine-readable Name:** ncids_audience_guide_card
- **Description:** Feature guide card content on NCIDS Home and Landing Pages. 

## Local Fields

### Heading
* **Field Name:** field_container_heading (_existing field_)
* **Label:** Heading
* **Type:** text plain, string
* **Required:** No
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

### Form Display

- Heading
- Audience Guide Card Image
- Guide Card Links