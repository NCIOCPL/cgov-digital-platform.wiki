# Image Carousel Bundle

[Back to entity type](cm_doc_content_entity_block_content.md)

## Basic Information

* **Bundle ID:** `cgov_image_carousel`
* **Label:** Image Carousel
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

* field_carousel_images
  * **Display Label:** Images
  * **Type:** entity_reference
  * **Description:** Select the images to include in the Image Carousel.

  * **Required:** Yes
  * **Allowed media Types:**
    * [cgov_contextual_image](cm_doc_entity_media_cgov_contextual_image.md)
    * [cgov_image](cm_doc_entity_media_cgov_image.md)
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

* field_carousel_image_title
  * **Display Label:** Image Carousel Title
  * **Type:** string
  * **Description:** Optional title to display above the image carousel on the front end.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
