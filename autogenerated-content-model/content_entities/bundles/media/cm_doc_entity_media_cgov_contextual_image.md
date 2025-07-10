# Contextual Image Bundle

[Back to entity type](cm_doc_content_entity_media.md)

## Basic Information

* **Bundle ID:** `cgov_contextual_image`
* **Label:** Contextual Image
* **Description:** No description available
* **Workflow:** [Simple Workflow](cm_doc_workflow_simple_workflow.md) (content_moderation, 2 states)

## Fields

* name
  * **Display Label:** Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* thumbnail
  * **Display Label:** Thumbnail
  * **Type:** image
  * **Description:** The thumbnail of the media item.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_accessible_version
  * **Display Label:** Accessibility Long Description
  * **Type:** string_long
  * **Description:** Used when the Alternative Text (alt text) is not sufficient to describe a complex chart, diagram, or infographic. Should not duplicate the alt text.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_caption
  * **Display Label:** Caption
  * **Type:** text_long
  * **Description:** Enter image caption [Displays below image]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_credit
  * **Display Label:** Photo Credit
  * **Type:** string
  * **Description:** Enter full name of photographer or copyright owner, such as Jane Doe, Getty Images, or iStock.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_display_enlarge
  * **Display Label:** Display Enlarge
  * **Type:** list_integer
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_media_image
  * **Display Label:** Image
  * **Type:** image
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_original_source
  * **Display Label:** Original Source
  * **Type:** string
  * **Description:** Used to provide a source for the content, such as VOL id or link from external site. [Does not display on front-end]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
