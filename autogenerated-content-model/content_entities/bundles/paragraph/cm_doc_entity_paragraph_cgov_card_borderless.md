# Borderless Full-Width Card Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `cgov_card_borderless`
* **Label:** Borderless Full-Width Card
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

* field_button_alt
  * **Display Label:** Button Alt Text
  * **Type:** string
  * **Description:** A description of the link destination for use by screen readers. Suggest using the title of the destination page.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_button_display
  * **Display Label:** Button Display
  * **Type:** list_string
  * **Description:** Choose if your card displays a button or not. If it does, button text and alt text should be provided.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_button_text
  * **Display Label:** Button Text
  * **Type:** string
  * **Description:** Text of the button pointing to the featured content.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_card_theme
  * **Display Label:** Card Theme
  * **Type:** list_string
  * **Description:** Changes the background color of the card.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_featured_item
  * **Display Label:** Featured Item
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** Yes
  * **Allowed node Types:**
    * All types allowed.
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_image_position
  * **Display Label:** Image Position
  * **Type:** list_string
  * **Description:** Choose if your card image displays on the right or the left of the text
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_card_longer_descr
  * **Display Label:** Longer Override Card Description
  * **Type:** string
  * **Description:** Used to override the page’s card description. Leave blank if no need to override.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_card_title
  * **Display Label:** Override Card Title
  * **Type:** string
  * **Description:** Used to override the page's card title. Leave blank if no need to override.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
