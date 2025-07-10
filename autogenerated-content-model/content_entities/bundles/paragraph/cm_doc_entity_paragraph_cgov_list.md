# List Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `cgov_list`
* **Label:** List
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

* field_list_items
  * **Display Label:** List Items
  * **Type:** entity_reference_revisions
  * **Description:** The list items for this list.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_internal_link](cm_doc_entity_paragraph_cgov_internal_link.md)
    * [cgov_external_link](cm_doc_entity_paragraph_cgov_external_link.md)
    * [cgov_media_link](cm_doc_entity_paragraph_cgov_media_link.md)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_list_item_style
  * **Display Label:** List Item Style
  * **Type:** list_string
  * **Description:** Select the styling for each list item.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_list_title
  * **Display Label:** Title
  * **Type:** string
  * **Description:** The title of this list.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
