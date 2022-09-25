>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Alternating Promo Block with Dark Text Box](https://github.com/NCIOCPL/cgov-digital-platform/issues/3490). This is not part of the system at this time.❗❗

A NCIDS Alternating Promo Block component, which includes an image, title, description, and [NCIDS Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action).

NCIDS Alternating Promo Blocks are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS Style.

## Properties
- **Display Name:** NCIDS Alternating Promo Block
- **Machine-readable Name:** ncids_alternating_promo_block
- **Description:** NCIDS Alternating Promo Block Component for Home and Landing Pages

### NCIDS Alternating Promo Block Component Styles
- Theme: Dark or Light
- Image Position: Left or Right

## Fields

### Promo Block Theme
- **Field Name:** field_promo_block_theme
- **Label:** Promo Block Theme
- **Type:** Dropdown
    - Dark
    - Light
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Changes the background color of the promo block.
- **Cardinality:** 1
- **Translatable:** No

### Image Position
- **Field Name:** field_image_position (_existing field_)
- **Label:** Image Position
- **Type:** Dropdown
    - Image Left
    - Image Right
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Choose if your NCIDS Promo Block image displays on the left or the right of the text.
- **Cardinality:** 1
- **Translatable:** No

### Alternating Promo Block Image
* **Field Name:** field_image_alternating_promo_block
* **Label:** Alternating Promo Block Image
* **Type:** Entity Reference
  * Allows media:image
* **Required**: No
* Rules: This pulls the "alternating promo block" crop from the referenced image for display
* Tooltip Text: Displays on NCIDS Alternating Promo Block components.
* **Cardinality:** 1
* **Translatable:** Yes

### Heading
* **Field Name:** field_container_heading (_existing field_)
* **Label:** Heading
* **Type:** text plain, string
* **Required:** No
* **Tooltip Text:** Heading for the NCIDS Promo Block component.
* **Cardinality:** 1
* **Translatable:** No

### Description
* **Field Name:** field_container_description
* **Label:** Description
* **Type:** text plain, long
* **Required:** no
* **Tooltip Text:** Description for the NCIDS Promo Block component.
* **Cardinality:** 1
* **Translatable:** No

### Call to Action Link
  * **Field Name:** field_primary_call_to_action_link (_existing field, if NCIDS Hero is created first_)
  * **Label:** Call to Action Link
  * **Type:** Paragraph
    * **Allowed Types:**
      * ncids_internal_call_to_action
      * ncids_external_call_to_action
      * ncids_media_call_to_action
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The primary call to action link to display.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

### Form Display Order
* Promo Block Theme
* Image Position
* Alternating Promo Block Image
* Heading
* Description
* Call to Action Link
