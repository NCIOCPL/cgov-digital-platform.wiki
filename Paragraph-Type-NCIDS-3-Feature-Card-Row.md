>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS 3 Feature Card Row](https://github.com/NCIOCPL/cgov-digital-platform/issues/3492). This is not part of the system at this time.❗❗


A NCIDS 3 Feature Card Row component, which displays three [NCIDS Feature Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card).

NCIDS 3 Feature Card Rows are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS with/without Title styles.

## Properties
* **Display Name:** NCIDS 3 Feature Card Row
* **Machine-readable Name:** ncids_3_feature_card_row
* **Description:** Container for displaying a row of 3 NCIDS feature cards.

### Allowable Contents

- [NCIDS Feature Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
- [NCIDS Feature Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
- [NCIDS Feature Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)
- [Raw HTML Content](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)

## Fields

### Heading
* **Field Name:** field_feature_card_heading (reuse field from existing Feature Card Row)
* **Label:** Heading
* **Type:** Text
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** Heading displays above the row of cards. Used to concisely describe the featured content.
* **Cardinality:** 1
* **Translatable:** No

### Cards
* **Field Name:** field_row_cards (reuse field from existing Feature Card Row)
* **Label:** Feature Cards
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * NCIDS Feature Cards
      * [NCIDS Feature Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
      * [NCIDS Feature Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
      * [NCIDS Feature Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)
      * [Raw HTML Content](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The NCIDS feature cards for this card container.
* **Cardinality:** 3
* **Translatable:** No
