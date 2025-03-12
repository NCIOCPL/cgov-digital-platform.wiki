The NCIDS Dynamic List allows advanced editors or site admins to display a Drupal View within a page

**An NCIDS Dynamic List can be placed in:**
* [NCIDS 2 Column Container on Home & Landing Pages](Paragraph-Type-NCIDS-2-Column-Container) - Main Contents
* Mini Landing Pages

## Properties

* **Display Name:** NCIDS Dynamic List
* **Machine-readable Name:** ncids_dynamic_list


## Fields

### List Title
* **Field Name:** field_list_title _(existing field)_
* **Label:** Title
* **Type:** Text (plain)
* **Required**: No
* **Max Characters:** 255
* **Tooltip Text:** The title of the list added to the NCIDS Dynamic list.
* **Cardinality:** 1
* **Translatable:** Yes

### Source View
* **Field Name:** field_source_view
* **Label:** Source View
* **Type:** Dropdown
* **Required**: No
* **Max Characters:** 255
* **Tooltip Text:** The source Drupal View for the items to display.
* **Cardinality:** 1
* **Translatable:** No

### Display
_NOTE:_ This field only displays once you have chosen a Source View.
* **Type:** Dropdown
  * **Options:** 
    * If Source View = Press Release then Options: "Home List Block", "Archive Block"
    * If Source View = Events then Options: "Upcoming Events", "Previous Events"
* **Required**: Yes
* **Max Characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** Yes

### Options
_NOTE:_ These fields only display once you have chosen a Source View.
#### Include View Title
* **Label:** Include View Title
* **Type:** Checkbox
* **Required**: No
* **Max Characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** Yes

#### Items Per Page
* **Label:** Items Per Page
* **Type:** Text input (plain)
* **Required**: No
* **Max Characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** Yes

#### Pagination
* **Type:** Dropdown
  * Default Settings
  * Full Pager
  * Mini Pager
  * Hide Pager (display a fixed number of items)
  * Hide Pager (display all items)
* **Required**: No
* **Max Characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** Yes

#### Argument
* **Label:** Include View Title
* **Type:** Text input (plain)
* **Required**: No
* **Max Characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** Yes

### View More Text
* **Field Name:** field_view_more_text _(existing field)_
* **Label:** Title
* **Type:** Text (plain)
* **Required**: No
* **Max Characters:** 50
* **Tooltip Text:** Text for button linking to all content within the dynamic list.
* **Cardinality:** 1
* **Translatable:** Yes


### View More Link
* **Field Name:** field_view_more_link _(existing field)_
* **Label:** View More Link
* **Type:** Entity Reference to Content
  * **Field Widget:** Entity Browser field
* **Selection Display:** Rendered Entity using Entity Browser Selected Entity
* **Required:** No
* **Tooltip Text:** None
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order

* List Title
* Source View
* Display (once Source View is chosen)
* Options (once Source View is chosen)
  * Include View Title
  * Items per page
  * Pagination
  * Argument
* View More Text
* View More Link

