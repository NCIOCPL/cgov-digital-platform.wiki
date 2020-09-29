Column Containers allow for different layouts. 

- [One Column Container](#one-column-container)
- [Two Column Container](#two-column-container)

## One Column Container
This is for use by the Cancer Types Landing Page and the Spanish Grants and Training.

### Properties

* **Display Name:** One Column Container
* **Machine-readable Name:** cgov_column_one
* **Description:** Container for content blocks and views.


### Fields

#### Title

NEED DETAILS :question::question::question::question:

#### Main Contents

  * **Field Name:** field_main_contents
  * **Label:** Main Contents
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * cgov_card_view:question::question:
      * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
      * [Content Block](Block-Type-Content-Blocks)
      * [List](Paragraph-Type-List)
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The main contents of this container.
  * **Cardinality:** Unlimited
  * **Translatable:** No

### Field Order

- Title
- Main Contents



## Two Column Container

This is for use by the bottom part of the News & Events Landing Page.

### Properties

* **Display Name:** Two Column Container
* **Machine-readable Name:** cgov_column_two
* **Description:** Container for two columns of content blocks and views.

### Fields

Fields default to Raw HTML Content

#### Main Contents
* **Field Name:** field_main_contents
* **Label:** Main Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * cgov_card_view:question::question:
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
    * [List](Paragraph-Type-List)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The main contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No

#### Secondary Contents

* **Field Name:** field_secondary_contents
* **Label:** Secondary Contents
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * cgov_card_view:question::question:
    * [Raw HTML (cgov_card_raw_html)](Block-Type-Raw-HTML-Content-Blocks)
    * [Content Block](Block-Type-Content-Blocks)
    * [List](Paragraph-Type-List)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The secondary contents of this container.
* **Cardinality:** Unlimited
* **Translatable:** No

### Form Display Order

* Main Contents
* Secondary Contents
