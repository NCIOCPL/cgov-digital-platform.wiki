Column Containers allow for different layouts. 

## Properties

* **Display Name:** Guide Card Row
* **Machine-readable Name:** cgov_guide_row
* **Description:** Container for guide cards

### Allowable Contents

- [Content Blocks (cgov_content_block)](/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Content-Blocks) 
- [Raw HTML Content Blocks (cgov_card_raw_html)](/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)



# One Column Container
This is for use by the Cancer Types Landing Page and the Spanish Grants and Training.

## Properties

* **Display Name:** One Column Container
* **Machine-readable Name:** cgov_column_one
* **Description:** Container for content blocks and views.

### Allowable Contents

- [Content Blocks (cgov_content_block)](Block-Type-Content-Blocks) 
- [Raw HTML Content Block (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)

## Fields

* **Main Contents**
  * **Field Name:** field_main_contents
  * **Label:** Main Contents
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * cgov_card_view
      * cgov_card_raw_html
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The main contents of this container.
  * **Cardinality:** Unlimited
  * **Translatable:** No

# Two Column Container
This is for use by the bottom part of the News & Events Landing Page.
* **Display Name:** Two Column Container
* **Machine-readable Name:** cgov_column_two
* **Description:** Container for two columns of content blocks and views.
* **Fields**
  * **Main Contents**
    * **Field Name:** field_main_contents
    * **Label:** Main Contents
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_view
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The main contents of this container.
    * **Cardinality:** Unlimited
    * **Translatable:** No
  * **Secondary Contents**
    * **Field Name:** field_secondary_contents
    * **Label:** Secondary Contents
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_view
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The secondary contents of this container.
    * **Cardinality:** Unlimited
    * **Translatable:** No

## Form Display Order

* Title
* Cards

