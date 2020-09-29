Feature Card Rows come in a variety of templates.

### Feature Card Row Types

- [Primary Feature Card Row](#primary-feature-card-row) has a colored background and white text, and hold three cards.
- [Secondary Feature Card Row](#secondary-feature-card-row) have a light background with colored text, and hold three cards. 
- [Title-First Feature Card Row](#title-first-feature-card-row) has a two-column and one-column alternate layout. It was designed for the Special Report template.  

### General Allowable Contents
- [Cards - Internal, External, Multimedia](paragraph-type-cards)
- [Raw HTML Content Blocks](Block-Type-Raw-HTML-Content-Blocks)

## Primary Feature Card Row

### Properties
* **Display Name:** Primary Feature Card Row
* **Machine-readable Name:** cgov_primary_feature_row
* **Description:** Container for Feature Cards displayed in the primary display style.

### Fields
#### Title

* **Field Name:** field_title
* **Label:** Title
* **Type:** Text Field
* **Required:** No
* **Max characters:** 255
* **Tooltip Text:** The text appearing at the top of the display on mobile.
* **Cardinality:** 1
* **Translatable:** No

#### Cards

* **Field Name:** field_row_cards
* **Label:** Cards
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [cgov_card_internal](paragraph-type-cards#internal-promotional-card)
    * [cgov_card_external](paragraph-type-cards#external-promotional-card)
    * [cgov_card_raw_html](Block-Type-Raw-HTML-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The cards for this card container.
* **Cardinality:** 3
* **Translatable:** No

### Form Display Order

* Title
* Cards

## Secondary Feature Card Row

### Properties

* **Display Name:** Secondary Feature Card Row
* **Machine-readable Name:** cgov_secondary_feature_row
* **Description:** Container for Feature Cards displayed in the secondary display style.

### Fields

#### Cards

  * **Field Name:** field_row_cards
  * **Label:** Cards
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * [cgov_card_internal](paragraph-type-cards#internal-promotional-card)
      * [cgov_card_external](paragraph-type-cards#external-promotional-card)
      * [cgov_card_raw_html](Block-Type-Raw-HTML-Content-Blocks)
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The cards for this card container.
  * **Cardinality:** 3
  * **Translatable:** No

### Form Display Order

* Title
* Cards

## Title-First Feature Card Row 

### Properties
- **Display Name:** Title-First Feature Card Row
- **Machine-readable Name:** cgov_titlefirst_row
- **Description:** row with left two column card and right one column card

### Fields

#### Two Column Feature Card

- **Field Name:** field_twocolumn_card [NEW NAME _ REVIEW :question::question::question:]
- **Label:** Featured Item
- **Type**:  Paragraphs
  - Using Asymmetrical Translation Widget
  - Allowed Types:
      - [cgov_card_internal](paragraph-type-cards#internal-promotional-card)
      - [cgov_card_external](paragraph-type-cards#external-promotional-card)
- **Required:** No
- **Max characters:** N/A
- **Tooltip Text:** Appears aligned left on desktop
- **Cardinality:** 1
- **Translatable:** No

#### One Column Feature Card

- **Field Name:** field_onecolumn_card [NEW NAME _ REVIEW :question::question::question:]
- **Label:** Featured Item
- **Type**:  Paragraphs
  - Using Asymmetrical Translation Widget
  - Allowed Types:
    * [cgov_card_internal](paragraph-type-cards#internal-promotional-card)
    * [cgov_card_external](paragraph-type-cards#external-promotional-card)
- **Required:** No
- **Max characters:** N/A
- **Tooltip Text:** Appears aligned right on desktop
- **Cardinality:** 1
- **Translatable:** No

### Form Display Order

- Two Column Feature Card
- One Column Feature Card 