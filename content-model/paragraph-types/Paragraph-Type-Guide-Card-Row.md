Guide Cards appear on Home and Landing pages. They come in sets of three, and can hold either Content Blocks, or Raw HTML content. 

## Properties

* **Display Name:** Guide Card Row
* **Machine-readable Name:** cgov_guide_row
* **Description:** Container for guide cards

### Allowable Contents

- [Content Blocks (cgov_content_block)](/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Content-Blocks) 
- [Raw HTML Content Blocks (cgov_card_raw_html)](/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)

Content Blocks are commonly used for guide cards, as they have formatted titles.

## Fields

### Title

* **Field Name:** field_title
* **Label:** Title
* **Type:** Text Field
* **Required:** No
* **Max characters:** 255
* **Tooltip Text:** The text appearing above the cards.
* **Cardinality:** 1
* **Translatable:** No

### Cards

* **Field Name:** field_guide_cards
* **Label:** Cards
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [Content Blocks (cgov_content_block)](Block-Type-Content-Blocks) 
    * [Raw HTML Content Blocks (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The cards for this card container.
* **Cardinality:** 3
* **Translatable:** No

## Form Display Order

* Title
* Cards

