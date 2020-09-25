# Paragraph Type Multimedia Card Row

The multimedia card row can be used on Home and Landing pages. It has one multimedia item (video or infographic) and one general feature card. 

## Properties

* **Display Name:** Multimedia Row
* **Machine-readable Name:** cgov_multimedia_row
* **Description:** Multimedia row with media player and featured item.

### Allowable Contents

- [Cards (Multimedia, Internal, External)](paragraph-type-cards)
- [Raw HTML Content Block](Block-Type-Raw-HTML-Content-Blocks)


## Fields

### Multimedia Card

* **Field Name:** field_mm_cards
* **Label:** Multimedia Item
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * Multimedia Card (cgov_card_multimedia)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The multimedia card for the multimedia row.
* **Cardinality:** 1
* **Translatable:** No

### Feature Card

* **Field Name:** field_one_card
* **Label:** Featured Item
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * Internal (cgov_card_internal)
    * External Card (cgov_card_external)
    * Raw HTML Content (cgov_card_raw_html)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The feature card for the multimedia row.
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order

* Multimeida card
* Feature card 

