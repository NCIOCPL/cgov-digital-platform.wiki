>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Create NCIDS Dynamic List](https://github.com/NCIOCPL/cgov-digital-platform/issues/4070). This is not part of the system at this time.❗❗

Dynamic list of items based on a Drupal view.

**An NCIDS Dynamic List can be placed in:**
* [NCIDS 2 Column Container](Paragraph-Type-NCIDS-2-Column-Layout) - first column
* **NOTE:** this list will expand, but for now, we are only including it in the 2-column container.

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
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes

### Number of Items to Display
* **Field Name:** field_num_display_items
* **Label:** Number of Items to Display
* ** Type:** Text input
  * Only allows integers
  * Minimum: 3
  * Maximum: 25
  * Default: 5
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** Select how many items to display in the list.
  * Remember to include guidance for which values to use based on page.
* **Cardinality:** 1
* **Translatable:** No

### Source View
* **Field Name:** :question::question::question:
* **Label:** Source View
* **Type:** Dropdown
* **Required**: No
* **Max Characters:** 255
* **Tooltip Text:** The source Drupal View for the items to display.
* **Cardinality:** 1
* **Translatable:** No

### Display
* Update this with default Drupal fields

### View More Text
* **Field Name:** field_view_more_text _(existing field)_
* **Label:** Title
* **Type:** Text (plain)
* **Required**: No
* **Max Characters:** 50
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes

### View More Link
* **Field Name:** field_view_more_link _(existing field)_
* **Label:** View More Link
* **Type:** Entity Reference to Content
* **Field Widget:** Entity Browser field
* **Selection Display:** Rendered Entity using Entity Browser Selected Entity
* **Required:** Yes
* **Tooltip Text:** None
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order

* List Title
* Source View
  * Depending on chosen source, other options will display
* Display
  * Other stuff that comes with Display
* View More Text
* View More Link

