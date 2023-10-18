A NCIDS 2 Column Layout, which displays an [NCIDS Dynamic List](paragraph-type-ncids-dynamic-list) in the first column and Raw HTML Content in the second column.

This is for use at bottom part of the News & Events Landing Page.

## Properties

* **Display Name:** NCIDS 2 Column Container
* **Machine-readable Name:** ncids_column_two
* **Description:** Container for two columns of views and content blocks.

## Fields

### Main Contents

* **Field Name:** field_main_contents _(existing field)_
* **Label:** Main Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
    * [NCIDS Dynamic List](Paragraph-Type-NCIDS-Dynamic-List)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The main contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No
* **Default:** NCIDS Dynamic List


### Secondary Contents

* **Field Name:** field_secondary_contents _(existing field)_
* **Label:** Secondary Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
    * [NCIDS Dynamic List](Paragraph-Type-NCIDS-Dynamic-List)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The secondary contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No
* **Default:** Raw HTML Block

### Form Display Order

* Main Contents
* Secondary Contents