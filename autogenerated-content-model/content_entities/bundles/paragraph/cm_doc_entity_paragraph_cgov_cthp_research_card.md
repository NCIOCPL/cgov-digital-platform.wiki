# CTHP Research Card Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `cgov_cthp_research_card`
* **Label:** CTHP Research Card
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

* field_cthp_research_page
  * **Display Label:** Research Page
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed node Types:**
    * [cgov_cancer_research](cm_doc_entity_node_cgov_cancer_research.md)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
