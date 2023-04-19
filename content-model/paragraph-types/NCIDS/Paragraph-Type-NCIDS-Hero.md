>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Hero](https://github.com/NCIOCPL/cgov-digital-platform/issues/3488). This is not part of the system at this time.❗❗

A NCIDS Hero component, which displays an image and tagline, and optional primary [NCIDS Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action) and secondary [NCIDS Call to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action-strip).

NCIDS Heros are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS Style.

## Properties

* **Display Name:** NCIDS Hero
* **Machine-readable Name:** ncids_hero
* **Description:** NCIDS Hero Component for Home and Landing Pages

### NCIDS Hero Component Styles

- Hero with Tagline
- Hero with Primary Call to Action 
- Hero with Primary and Secondary Calls to Action

## Fields

### NCIDS Widescreen Hero Image
* **Field Name:** field_widescreen_hero
* **Label:** Widescreen Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The widescreen hero image [2800 x 854 px]
* **Cardinality:** 1
* **Translatable:** No

### NCIDS Desktop Hero Image
* **Field Name:** field_desktop_hero
* **Label:** Desktop Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The desktop hero image [2048 x 854 px]
* **Cardinality:** 1
* **Translatable:** No

### NCIDS Tablet Large Hero Image
* **Field Name:** field_tablet_large_hero
* **Label:** Tablet Large Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The tablet large hero image [1760 x 854 px]
* **Cardinality:** 1
* **Translatable:** No

### NCIDS Tablet Hero Image
* **Field Name:** field_tablet_hero
* **Label:** Tablet Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The tablet hero image [1280 x 720 px]
* **Cardinality:** 1
* **Translatable:** No

### NCIDS Mobile Large Hero Image
* **Field Name:** field_mobile_large_hero
* **Label:** Mobile Large Hero Image
* **Type:** image
    * Allow alt field
    * Disable Title field
    * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The mobile large hero image [960 x 540 px]
* **Cardinality:** 1
* **Translatable:** No

### NCIDS Mobile Hero Image
* **Field Name:** field_mobile_hero
* **Label:** Mobile Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The mobile hero image [640 x 640 px]
* **Cardinality:** 1
* **Translatable:** No

### Tagline

* **Field Name:** field_tagline (_existing field_)
* **Label:** Tagline
* **Type:** text (plain)
* **Required:** yes
* **Max Characters:** 255 
* **Tooltip Text:** The tagline
* **Cardinality:** 1
* **Translatable:** No

### Primary Call to Action Link
  * **Field Name:** field_link_button (_existing field, if NCIDS Alternating Promo Block is created first_)
  * **Label:** Primary Call to Action Link
  * **Type:** Paragraph
    * **Allowed Types:**
      * ncids_link_button_internal
      * ncids_link_button_external
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The primary call to action link to display.
  * **Cardinality:** 1
  * **Translatable:** Yes

### Supporting Calls to Action
  * **Field Name:** field_cta_strip
  * **Label:** Supporting Calls to Action
  * **Type:** Paragraph
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * ncids_call_to_action_strip
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The supporting calls to action to display.
  * **Cardinality:** 1
  * **Translatable:** Yes

### Form Display Order
* Tagline
* Primary Call to Action
* Supporting Calls to Action
* Widescreen Hero Image
* Desktop Hero Image
* Tablet Large Hero Image
* Tablet Hero Image
* Mobile Large Hero Image
* Mobile Hero Image
