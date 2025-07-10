# NCIDS Imageless Card Group Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_imageless_card_group`
* **Label:** NCIDS Imageless Card Group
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
  * **Description:** Displays above the group of cards. Used to concisely describe the featured content.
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

* field_imgless_crd_grp_display
  * **Display Label:** Card Layout Display
  * **Type:** list_string
  * **Description:** Sets the number of cards to display in a row, in either a 1, 2, or 3-card layout per row.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_row_cards_unlimited
  * **Display Label:** Imageless Cards
  * **Type:** entity_reference_revisions
  * **Description:** There is no maximum number of Imageless Cards to be added to the Group.
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_imageless_card_internal](cm_doc_entity_paragraph_ncids_imageless_card_internal.md)
    * [ncids_imageless_card_external](cm_doc_entity_paragraph_ncids_imageless_card_external.md)
    * [ncids_imageless_card_multimedia](cm_doc_entity_paragraph_ncids_imageless_card_multimedia.md)
  * **Cardinality:** Unlimited
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
