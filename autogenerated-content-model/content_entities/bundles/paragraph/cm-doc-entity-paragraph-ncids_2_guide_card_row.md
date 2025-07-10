# NCIDS 2 Guide Card Row Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `ncids_2_guide_card_row`
* **Label:** NCIDS 2 Guide Card Row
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

* field_image_desc_guide_cards
  * **Display Label:** Cards
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [ncids_guide_card_img_desc](cm-doc-entity-paragraph-ncids_guide_card_img_desc)
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
  * **Cardinality:** 2
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
