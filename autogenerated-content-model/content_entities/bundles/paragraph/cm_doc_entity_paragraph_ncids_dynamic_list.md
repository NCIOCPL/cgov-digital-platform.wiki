# NCIDS Dynamic List Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_dynamic_list`
* **Label:** NCIDS Dynamic List
* **Description:** No description available

## Fields

* parent_id
  * **Display Label:** Parent ID
  * **Type:** string
  * **Description:** The ID of the parent entity of which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent_type
  * **Display Label:** Parent type
  * **Type:** string
  * **Description:** The entity parent type to which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent_field_name
  * **Display Label:** Parent field name
  * **Type:** string
  * **Description:** The entity parent field name to which this entity is referenced.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* behavior_settings
  * **Display Label:** Behavior settings
  * **Type:** string_long
  * **Description:** The behavior plugin settings
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_list_title
  * **Display Label:** List Title
  * **Type:** string
  * **Description:** The title of the list added to the NCIDS Dynamic list. 
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_source_view
  * **Display Label:** Source View
  * **Type:** viewsreference
  * **Description:** The source Drupal View for the items to display.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_view_more_link
  * **Display Label:** View More Link
  * **Type:** entity_reference
  * **Description:** The page containing the full listing of items.
  * **Required:** No
  * **Allowed node Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** No

* field_view_more_text
  * **Display Label:** View More Text
  * **Type:** string
  * **Description:** Text for button linking to all content within the dynamic list.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
