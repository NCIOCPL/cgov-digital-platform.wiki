# NCIDS Image Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `ncids_image`
* **Label:** NCIDS Image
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

* field_ncids_img_para_ratio
  * **Display Label:** Image Crop Display
  * **Type:** list_string
  * **Description:** Sets the aspect ratio for the image at 1:1, 4:3, or 16:9.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** Image with caption to be added to the 2 Column Layout
  * **Required:** Yes
  * **Allowed media Types:**
    * [cgov_image](cm-doc-entity-media-cgov_image)
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
