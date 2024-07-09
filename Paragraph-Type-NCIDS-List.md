An NCIDS List component, which displays Internal, External, and Media list items.

NCIDS Lists are placed inside of the [Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Mini-Landing-Page#contents) of Mini Landing pages with the NCIDS style.

## Properties
* **Display Name:** NCIDS List
* **Machine-readable Name:** ncids_list
* **Description:** Container for displaying a list of items.

### Allowable Contents

- [Internal Link (cgov_internal_link)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#internal-link)
- [External Link (cgov_external_link)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#external-link)
- [Media Link (cgov_imedia_link)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#media-link)

## Fields

### Heading
* **Field Name:** field_list_title (_reuse from existing `cgov_list`?)
* **Label:** Heading
* **Type:** Text
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The heading of this list.
* **Cardinality:** 1
* **Translatable:** No

- **Field Name:** field_list_item_style
- **Label:** List Item Style
- **Type**: Dropdown
  - Title and Description (value: `list_item_title_desc`)
  - Title, Description, and Image (value: `list_item_title_desc_image`)
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Select the styling for each list item.
- **Cardinality:** 1
- **Translatable:** No

### List Items

  * **Field Name:** field_list_items
  * **Label:** List Items
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * [cgov_internal_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#internal-link)
      * [cgov_external_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#external-link)
      * [cgov_media_link](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Links#media-link)
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The list items for this list.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

## Form Display Order

* Heading
* List Item Style
* List Items
