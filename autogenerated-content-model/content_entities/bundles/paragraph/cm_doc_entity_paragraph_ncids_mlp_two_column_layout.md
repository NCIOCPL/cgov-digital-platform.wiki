# NCIDS 2 Column Layout Bundle

[Back to entity type](cm_doc_content_entity_paragraph)

## Basic Information

* **Bundle ID:** `ncids_mlp_two_column_layout`
* **Label:** NCIDS 2 Column Layout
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

* field_left_content
  * **Display Label:** Left Content
  * **Type:** entity_reference_revisions
  * **Description:** Content on the left side of this layout.
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_content_block](cm_doc_entity_paragraph_ncids_content_block)
    * [ncids_summary_box](cm_doc_entity_paragraph_ncids_summary_box)
    * [cgov_card_raw_html](cm_doc_entity_paragraph_cgov_card_raw_html)
  * **Cardinality:** 1
  * **Translatable:** No

* field_right_content
  * **Display Label:** Right Content
  * **Type:** entity_reference_revisions
  * **Description:** Content on the right side of this layout.
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_content_block](cm_doc_entity_paragraph_ncids_content_block)
    * [ncids_feature_card_internal](cm_doc_entity_paragraph_ncids_feature_card_internal)
    * [ncids_feature_card_external](cm_doc_entity_paragraph_ncids_feature_card_external)
    * [ncids_feature_card_multimedia](cm_doc_entity_paragraph_ncids_feature_card_multimedia)
    * [ncids_summary_box](cm_doc_entity_paragraph_ncids_summary_box)
    * [cgov_card_raw_html](cm_doc_entity_paragraph_cgov_card_raw_html)
    * [ncids_image](cm_doc_entity_paragraph_ncids_image)
    * [ncids_video](cm_doc_entity_paragraph_ncids_video)
  * **Cardinality:** 1
  * **Translatable:** No

* field_two_column_layout_display
  * **Display Label:** 2 Column Layout Display
  * **Type:** list_string
  * **Description:** Sets the display for two columns, in either a 50/50 or 66/33 split (content on the left takes up 2/3 of your page and content on the right takes up 1/3).
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No



---

*Generated on: 2025-07-10 10:02:40 EDT*
