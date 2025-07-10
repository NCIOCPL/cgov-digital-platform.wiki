# External Link Block Bundle

[Back to entity type](cm_doc_content_entity_block_content.md)

## Basic Information

* **Bundle ID:** `cgov_external_link_block`
* **Label:** External Link Block
* **Description:** No description available
* **Workflow:** [Simple Workflow](cm_doc_workflow_simple_workflow.md) (content_moderation, 2 states)

## Fields

* info
  * **Display Label:** Block description
  * **Type:** string
  * **Description:** A brief description of your block.
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* reusable
  * **Display Label:** Reusable
  * **Type:** boolean
  * **Description:** A boolean indicating whether this block is reusable.
  * **Required:** No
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
  * **Description:** Used to override the page's card description. Leave blank if no need to override. [Displays on Feature Cards.]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_card_title
  * **Display Label:** Card Title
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
