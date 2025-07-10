# NCIDS Call to Action Strip Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_call_to_action_strip`
* **Label:** NCIDS Call to Action Strip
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

* field_cta_link_buttons
  * **Display Label:** Links
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_link_button_internal](cm_doc_entity_paragraph_ncids_link_button_internal.md)
    * [ncids_link_button_external](cm_doc_entity_paragraph_ncids_link_button_external.md)
  * **Cardinality:** 3
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
