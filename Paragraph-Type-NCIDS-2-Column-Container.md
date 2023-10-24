>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Build NCIDS 2 Column Container](https://github.com/NCIOCPL/cgov-digital-platform/issues/4013). This is not part of the system at this time.❗❗

An NCIDS 2 Column Container, which displays:
* Main Contents (column 1): an [NCIDS Dynamic List](paragraph-type-ncids-dynamic-list), [Raw HTML Content](Block-Type-Raw-HTML-Content-Blocks), [Content Block](Block-Type-Content-Blocks)
* Secondary Contents (column 2): [Raw HTML Content](Block-Type-Raw-HTML-Content-Blocks), [Content Block](Block-Type-Content-Blocks)

This is for use at bottom part of the News & Events Landing Page.

## Properties

* **Display Name:** NCIDS 2 Column Container
* **Machine-readable Name:** ncids_two_column_container
* **Description:** Container for two columns of views and content blocks.

## Fields

### Main Contents

* **Field Name:** field_main_contents _(existing field)_
* **Label:** Main Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:** (order matters)
    * [NCIDS Dynamic List](Paragraph-Type-NCIDS-Dynamic-List)
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The main contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No


### Secondary Contents

* **Field Name:** field_secondary_contents _(existing field)_
* **Label:** Secondary Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:** (order matters)
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The secondary contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No

### Form Display Order

* Main Contents
* Secondary Contents