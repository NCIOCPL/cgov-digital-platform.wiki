

Dynamic list of items based on a Drupal view.

## Properties

* **Display Name:** Dynamic List
* **Machine-readable Name:** cgov_dynamic_list



**A dynamic list can be placed in:**

* Mini landing page contents
* Column one main contents
* Column two main contents
* Column two secondary contents




## Fields

### List Title

* **Field Name:** field_list_title
* **Label:** Title
* **Type:** Text (plain)
* **Required**: No
* **Max Characters:** 255
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes

### Source View
* **Field Name:** :question::question::question:
* **Label:** Source View
* **Type:** Dropdown
* **Required**: No
* **Max Characters:** 255
* **Tooltip Text:** The source Drupal View for the items to display.
* **Cardinality:** 1
* **Translatable:** No

### View More Text and View More Link
The View More text and View More link do not display. 

## Form Display Order

* List Title
* Source View
  * Depending on chosen source, other options will display
* View More Text
* View More Link

