# Media Link Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `cgov_media_link`
* **Label:** Media Link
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

* field_media_link
  * **Display Label:** Link
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** Yes
  * **Allowed media Types:**
    * [cgov_file](cm-doc-entity-media-cgov_file)
    * [cgov_infographic](cm-doc-entity-media-cgov_infographic)
    * [cgov_video](cm-doc-entity-media-cgov_video)
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm-doc-entity-media-cgov_image)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_list_description
  * **Display Label:** Override List Description
  * **Type:** string_long
  * **Description:** Override description used in lists.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_title
  * **Display Label:** Override Title
  * **Type:** string
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
