# NCIDS Guide Card with Image and Description Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_guide_card_img_desc`
* **Label:** NCIDS Guide Card with Image and Description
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
  * **Description:** Displays above the guide card. Used to concisely describe the featured content.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_guide_card_description
  * **Display Label:** Card Description
  * **Type:** string
  * **Description:** Displays below image. Should provide context for the card's button links.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_guide_card
  * **Display Label:** Image
  * **Type:** image
  * **Description:** Displays below the heading and above the card description. Keep 16:9 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_link_buttons
  * **Display Label:** Links for Guide Card Buttons
  * **Type:** entity_reference_revisions
  * **Description:** The link buttons to display. Minimum of two, maximum of 6.
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_link_button_external](cm_doc_entity_paragraph_ncids_link_button_external.md)
    * [ncids_link_button_internal](cm_doc_entity_paragraph_ncids_link_button_internal.md)
  * **Cardinality:** 6
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
