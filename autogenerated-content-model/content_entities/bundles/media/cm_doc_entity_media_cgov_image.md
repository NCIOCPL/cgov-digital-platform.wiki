# Image Bundle

[Back to entity type](cm_doc_content_entity_media.md)

## Basic Information

* **Bundle ID:** `cgov_image`
* **Label:** Image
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

* field_ncids_promo_art_16x9
  * **Display Label:** NCIDS Promo Art 16:9
  * **Type:** image
  * **Description:** NCIDS Promo Art 16:9 : 1696px x 954px minimum dimensions. Keep 16:9 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_ncids_promo_art_1x1
  * **Display Label:** NCIDS Promo Art 1:1
  * **Type:** image
  * **Description:** NCIDS Promo Art 1:1 : 890px x 890px minimum dimensions. Keep 1:1 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* field_ncids_promo_art_4x3
  * **Display Label:** NCIDS Promo Art 4:3
  * **Type:** image
  * **Description:** NCIDS Promo Art 4:3 : 700x525px minimum dimensions. Keep 4:3 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_original_source
  * **Display Label:** Original Source
  * **Type:** string
  * **Description:** Used to provide a source for the content, such as VOL id or link from external site. [Does not display on front-end]
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_img_featured
  * **Display Label:** Feature Card Override
  * **Type:** image
  * **Description:** Feature Card: 425x319px minimum dimensions. Keep 4:3 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_img_panoramic
  * **Display Label:** Panoramic Override
  * **Type:** image
  * **Description:** Panoramic: 785x441px minimum dimensions. Keep 16:9 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_img_social_media
  * **Display Label:** Social Media Override
  * **Type:** image
  * **Description:** Social Media: 600x450px minimum dimensions. Keep 4:3 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_override_img_thumbnail
  * **Display Label:** Thumbnail Override
  * **Type:** image
  * **Description:** Thumbnail: 230x173px minimum dimensions. Keep 4:3 aspect ratio.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 09:37:38 EDT*
