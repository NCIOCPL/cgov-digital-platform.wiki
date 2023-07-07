>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Guide Card](https://github.com/NCIOCPL/cgov-digital-platform/issues/3942). This is not part of the system at this time.❗❗

An NCIDS Guide Card component, which includes heading and list of [Link Buttons](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Link-Button).

NCIDS Guide Card can be placed in the [Cards field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-3-Guide-Card-Row#cards) on a NCIDS 3 Guide Card Row.

## Properties
- **Display Name:** NCIDS Guide Card
- **Machine-readable Name:** ncids_guide_card
- **Description:** Feature guide card content on NCIDS Home and Landing Pages. 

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
- Links