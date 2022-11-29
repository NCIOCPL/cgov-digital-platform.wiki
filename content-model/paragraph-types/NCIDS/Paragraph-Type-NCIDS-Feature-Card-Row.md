>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Feature Card Row with Three Cards](https://github.com/NCIOCPL/cgov-digital-platform/issues/3492). This is not part of the system at this time.❗❗


A NCIDS Feature Card Row component, which displays three [NCIDS Feature Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card).

NCIDS Feature Card Rows are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS Style.

## Properties
* **Display Name:** NCIDS Feature Card Row
* **Machine-readable Name:** ncids_feature_card_row
* **Description:** NCIDS Feature Card Row component for Home and Landing Pages

### Allowable Contents

- [NCIDS Internal Feature Cards (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#internal-feature-card)
- [NCIDS External Feature Cards (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#external-feature-card)
- [NCIDS Media Cards (ncids_card_media)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#multimedia-card)

## Fields

### Cards
* **Field Name:** field_feature_cards (reuse field from existing Feature Card Row)
* **Label:** Cards
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * NCIDS Feature Cards
      * [NCIDS Internal Feature Cards (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#internal-feature-card)
      * [NCIDS External Feature Cards (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#external-feature-card)
      * [NCIDS Media Cards (ncids_card_media)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card#multimedia-card)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The NCIDS Feature Cards for this card container.
* **Cardinality:** 3
* **Translatable:** No
