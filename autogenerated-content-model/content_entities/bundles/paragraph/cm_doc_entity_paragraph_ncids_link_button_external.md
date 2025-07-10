# NCIDS Link Button External Bundle

[Back to entity type](cm_doc_content_entity_paragraph.md)

## Basic Information

* **Bundle ID:** `ncids_link_button_external`
* **Label:** NCIDS Link Button External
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
  * **Display Label:** Link Button Alt Text
  * **Type:** string
  * **Description:** A description of the link button destination for use by screen readers. Suggest using the title of the destination page if link button title is not the same.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_button_text
  * **Display Label:** Link Button Title
  * **Type:** string
  * **Description:** Title of link destination.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** No

* field_external_link
  * **Display Label:** Link
  * **Type:** link
  * **Description:** Enter the full URL starting with https://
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



---

*Generated on: 2025-07-10 09:37:38 EDT*
