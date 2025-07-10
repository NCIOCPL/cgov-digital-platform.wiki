# NCIDS Wide Guide Card Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_wide_guide_card`
* **Label:** NCIDS Wide Guide Card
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
  * **Display Label:** Title
  * **Type:** string
  * **Description:** Displays above the body text and call-to-action buttons. Used to concisely describe the featured content.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_html_content
  * **Display Label:** Description
  * **Type:** text_long
  * **Description:** Displays in the box to the left of the image. Should provide context for the card's call-to-action buttons.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_image_guide_card
  * **Display Label:** Image
  * **Type:** image
  * **Description:** Displays to the right of the content and call-to-action buttons. Keep 1:1 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_three_link_buttons
  * **Display Label:** Links for Wide Guide Card Buttons
  * **Type:** entity_reference_revisions
  * **Description:** The call-to-action buttons to display. Minimum of two (2), maximum of three (3).
  * **Required:** Yes
  * **Allowed Paragraph Types:**
    * [ncids_link_button_internal](cm_doc_entity_paragraph_ncids_link_button_internal.md)
    * [ncids_link_button_external](cm_doc_entity_paragraph_ncids_link_button_external.md)
  * **Cardinality:** 3
  * **Translatable:** No



---

*Generated on: 2025-07-10 09:37:38 EDT*
