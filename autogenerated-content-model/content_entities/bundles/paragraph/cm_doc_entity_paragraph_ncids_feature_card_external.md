# NCIDS Card External Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_feature_card_external`
* **Label:** NCIDS Card External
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
  * **Translatable:** Yes

* field_override_card_description
  * **Display Label:** Card Description
  * **Type:** string
  * **Description:** Add description of content.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_card_title
  * **Display Label:** Card Title
  * **Type:** string
  * **Description:** Add card title for page.
  * **Required:** Yes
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
