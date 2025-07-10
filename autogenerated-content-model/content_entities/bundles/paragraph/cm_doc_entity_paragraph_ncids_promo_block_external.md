# NCIDS Promo Block External Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_promo_block_external`
* **Label:** NCIDS Promo Block External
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
  * **Description:** A description of the link destination for use by screen readers. Suggest using the title of the destination page. Include the text of the button.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_button_text
  * **Display Label:** Button Text
  * **Type:** string
  * **Description:** Text to be displayed on button. Should guide users to take desired call to action.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_external_link_display
  * **Display Label:** External Link Display
  * **Type:** list_string
  * **Description:** The external link icon automatically displays for a hyperlink that isn&rsquo;t a .gov. Use this option to override the external link icon display rules.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_featured_url
  * **Display Label:** Featured Item Url
  * **Type:** link
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_image_position_promo
  * **Display Label:** Image Position
  * **Type:** list_string
  * **Description:** Select whether to display an image left or right, or no image. When adding multiple Promo Blocks, recommend alternating the image display and adding no more than 2-3 blocks together.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_ncids_theme
  * **Display Label:** Theme
  * **Type:** list_string
  * **Description:** Changes the background color of the promo block.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_description
  * **Display Label:** Description
  * **Type:** string
  * **Description:** Add description of promotional content.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_override_image_promotional
  * **Display Label:** Promotional Image
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** No
  * **Allowed media Types:**
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_title
  * **Display Label:** Title
  * **Type:** string
  * **Description:** Title of promotional content. Can be action-oriented or the page title.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
