# Multimedia Row Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `cgov_multimedia_row`
* **Label:** Multimedia Row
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

* field_mm_feature_card
  * **Display Label:** Feature Card
  * **Type:** entity_reference_revisions
  * **Description:** The feature card for the multimedia row.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_internal](cm_doc_entity_paragraph_cgov_card_internal.md)
    * [cgov_card_external](cm_doc_entity_paragraph_cgov_card_external.md)
    * [cgov_card_raw_html](cm_doc_entity_paragraph_cgov_card_raw_html.md)
  * **Cardinality:** 1
  * **Translatable:** No

* field_mm_media_item
  * **Display Label:** Multimedia Card
  * **Type:** entity_reference
  * **Description:** The multimedia card for the multimedia row.
  * **Required:** No
  * **Allowed media Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
