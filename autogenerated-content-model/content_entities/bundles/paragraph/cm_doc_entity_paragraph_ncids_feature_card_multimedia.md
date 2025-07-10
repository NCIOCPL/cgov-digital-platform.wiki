# NCIDS Card Multimedia Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_feature_card_multimedia`
* **Label:** NCIDS Card Multimedia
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

* field_featured_media
  * **Display Label:** Featured Media
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** Yes
  * **Allowed media Types:**
    * [cgov_file](cm_doc_entity_media_cgov_file.md)
    * [cgov_infographic](cm_doc_entity_media_cgov_infographic.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_card_description
  * **Display Label:** Card Description
  * **Type:** string
  * **Description:** Used to override the page's card description. Leave blank if no need to override.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_card_title
  * **Display Label:** Card Title
  * **Type:** string
  * **Description:** Used to override the page's card title. Leave blank if no need to override.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
