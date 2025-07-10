# CTHP Video Card Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `cgov_cthp_video_card`
* **Label:** CTHP Video Card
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

* field_cthp_card_theme
  * **Display Label:** CTHP Card Theme
  * **Type:** list_string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_cthp_card_title
  * **Display Label:** CTHP Card Title
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_cthp_override_description
  * **Display Label:** Override Card Description
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_cthp_target_link
  * **Display Label:** Target URL
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_external_link](cm-doc-entity-paragraph-cgov_external_link)
    * [cgov_internal_link](cm-doc-entity-paragraph-cgov_internal_link)
    * [cgov_media_link](cm-doc-entity-paragraph-cgov_media_link)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_cthp_video
  * **Display Label:** Video
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_video](cm-doc-entity-media-cgov_video)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 11:25:30 EDT*
