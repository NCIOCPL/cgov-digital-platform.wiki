# NCIDS Optional Heading 3 Feature Card Row Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `ncids_3_feature_row_opt_head`
* **Label:** NCIDS Optional Heading 3 Feature Card Row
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

* field_container_heading
  * **Display Label:** Heading
  * **Type:** string
  * **Description:** Displays above the row of cards. Used to concisely describe the featured content.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_heading_visibility
  * **Display Label:** Heading Visibility
  * **Type:** list_string
  * **Description:** Display heading on page, or use only for screen readers.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_row_cards
  * **Display Label:** Feature Cards
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [ncids_feature_card_internal](cm-doc-entity-paragraph-ncids_feature_card_internal)
    * [ncids_feature_card_external](cm-doc-entity-paragraph-ncids_feature_card_external)
    * [ncids_feature_card_multimedia](cm-doc-entity-paragraph-ncids_feature_card_multimedia)
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
  * **Cardinality:** 3
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
