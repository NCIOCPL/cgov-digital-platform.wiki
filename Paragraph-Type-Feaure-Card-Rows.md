Feature Card Rows come in a variety of templates and funcitons.

Primary Feature Card Rows have a colored background and white text, and hold three cards.

Secondary Feature Card Rows have a light background with colored text, and hold three cards. 

Title-First Feature Card Row 

## Properties

### Feature Card Row Types

- Primary
- Secondary
- Title-First

### Allowable Contents

- [Cards - Internal, External, Multimedia](/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-cards)
- [Raw HTML Content Blocks](/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)


## Fields

### Primary Feature Card Row

* **Display Name:** Primary Feature Card Row
* **Machine-readable Name:** cgov_primary_feature_row
* **Description:** Container for Feature Cards displayed in the primary display style.
* **Fields**
  * **Title**
    * **Field Name:** field_title
    * **Label:** Title
    * **Type:** Text Field
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** The text appearing at the top of the display on mobile.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Cards**
    * **Field Name:** field_row_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** 3
    * **Translatable:** No

### Secondary Feature Card Row

* **Display Name:** Secondary Feature Card Row
* **Machine-readable Name:** cgov_secondary_feature_row
* **Description:** Container for Feature Cards displayed in the secondary display style.
* **Fields**
  * **Cards**
    * **Field Name:** field_row_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** 3
    * **Translatable:** No

### Multimedia Row

* **Display Name:** Multimedia Row
* **Machine-readable Name:** cgov_multimedia_row
* **Description:** Multimedia row with media player and featured item.
* **Fields**
  * **Multimedia Item**
    * **Field Name:** field_mm_cards
    * **Label:** Multimedia Item
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_multimedia
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The multimedia item of the Multimedia row.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Featured Item**
    * **Field Name:** field_one_card
    * **Label:** Featured Item
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The featured item of the Multimedia row.
    * **Cardinality:** 1
    * **Translatable:** No

### Title-First Feature Card Row 

- **Display Name:** Title-First Feature Card Row
- **Machine-readable Name:** cgov_titlefirst_row
- **Description:** row with left two column card and right one column card
- **Fields**
  - **Two Column Feature Card**
    - **Field Name:** field_twocolumn_card [NEW NAME _ REVIEW]
    - **Label:** Featured Item
    - **Type**:  Paragraphs
      - Using Asymmetrical Translation Widget
      - Allowed Types:
        - cgov_card_internal
        - cgov_card_external
    - **Required:** No
    - **Max characters:** N/A
    - **Tooltip Text:** Appears aligned left on desktop
    - **Cardinality:** 1
    - **Translatable:** No
  - **One Column Feature Card**
    - **Field Name:** field_onecolumn_card [NEW NAME _ REVIEW]
    - **Label:** Featured Item
    - **Type**:  Paragraphs
      - Using Asymmetrical Translation Widget
      - Allowed Types:
        - cgov_card_internal
        - cgov_card_external
    - **Required:** No
    - **Max characters:** N/A
    - **Tooltip Text:** Appears aligned right on desktop
    - **Cardinality:** 1
    - **Translatable:** No

## Form Display Order

* List Title
* List Style
* List Items

