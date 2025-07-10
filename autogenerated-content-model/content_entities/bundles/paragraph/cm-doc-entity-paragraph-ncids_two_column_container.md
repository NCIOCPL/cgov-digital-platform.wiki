# NCIDS 2 Column Container Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `ncids_two_column_container`
* **Label:** NCIDS 2 Column Container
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

* field_main_contents
  * **Display Label:** Main Contents
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
    * [ncids_dynamic_list](cm-doc-entity-paragraph-ncids_dynamic_list)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_secondary_contents
  * **Display Label:** Secondary Contents
  * **Type:** entity_reference_revisions
  * **Description:** No description
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
  * **Cardinality:** Unlimited
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
