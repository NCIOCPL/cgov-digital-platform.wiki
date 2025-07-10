# Internal Feature Card Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `cgov_card_internal`
* **Label:** Internal Feature Card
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

* field_featured_item
  * **Display Label:** Featured Item
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** Yes
  * **Allowed node Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_card_description
  * **Display Label:** Override Card Description
  * **Type:** string
  * **Description:** Used to override the page's card description. Leave blank if no need to override. [Displays on Feature Cards.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_card_title
  * **Display Label:** Override Card Title
  * **Type:** string
  * **Description:** Used to override the page's card title. Leave blank if no need to override.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_image_promotional
  * **Display Label:** Override Promotional Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
