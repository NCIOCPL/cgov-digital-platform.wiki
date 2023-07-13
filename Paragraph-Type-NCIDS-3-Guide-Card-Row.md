>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS 3 Guide Card Row](https://github.com/NCIOCPL/cgov-digital-platform/issues/3943). This is not part of the system at this time.❗❗


A NCIDS 3 Guide Card Row component, which displays three [NCIDS Guide Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Guide-Card).

NCIDS 3 Guide Card Rows are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS with/without Title styles.

## Properties
* **Display Name:** NCIDS 3 Guide Card Row
* **Machine-readable Name:** ncids_3_guide_card_row
* **Description:** NCIDS 3 Guide Card Row Component for Home and Landing Pages

### Allowable Contents

- [NCIDS Guide Card (ncids_guide_card)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Guide-Card)

## Fields

### Heading
* **Field Name:** field_container_heading (should exist already)
* **Label:** Heading
* **Type:** Text
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** Optional heading to display above the row of cards. Used to concisely describe the contents of the guide card row.
* **Cardinality:** 1
* **Translatable:** No

### Cards

* **Field Name:** field_guide_cards
* **Label:** Cards
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [NCIDS Guide Card (ncids_guide_card)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Guide-Card)
    * Raw HTML Content
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 3
* **Translatable:** No
