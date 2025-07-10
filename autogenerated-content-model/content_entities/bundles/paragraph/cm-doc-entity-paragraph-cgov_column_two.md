# Two Column Container Bundle

[Back to entity type](cm-doc-content-entity-paragraph)

## Basic Information

* **Bundle ID:** `cgov_column_two`
* **Label:** Two Column Container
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
  * **Description:** The main contents of this container.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
    * [cgov_list](cm-doc-entity-paragraph-cgov_list)
    * [cgov_content_block](cm-doc-entity-paragraph-cgov_content_block)
    * [cgov_dynamic_list](cm-doc-entity-paragraph-cgov_dynamic_list)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_secondary_contents
  * **Display Label:** Secondary Contents
  * **Type:** entity_reference_revisions
  * **Description:** The secondary contents of this container.
  * **Required:** No
  * **Allowed Paragraph Types:**
    * [cgov_card_raw_html](cm-doc-entity-paragraph-cgov_card_raw_html)
    * [cgov_list](cm-doc-entity-paragraph-cgov_list)
    * [cgov_content_block](cm-doc-entity-paragraph-cgov_content_block)
    * [cgov_dynamic_list](cm-doc-entity-paragraph-cgov_dynamic_list)
  * **Cardinality:** Unlimited
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
