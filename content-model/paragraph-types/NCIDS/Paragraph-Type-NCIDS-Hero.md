>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Hero](https://github.com/NCIOCPL/cgov-digital-platform/issues/3488). This is not part of the system at this time.❗❗

A NCIDS Hero component, which displays an image and tagline, and optional primary [NCIDS Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action) and secondary [NCIDS Calls to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action-strip).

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

### NCIDS Desktop Hero Image
* **Field Name:** field_desktop_hero
* **Label:** Desktop Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The desktop image for the NCIDS Hero component
* **Cardinality:** 1
* **Translatable:** No

_NOTE:_ Should we reuse this existing field_desktop_hero field from [Hero Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#desktop-banner)?

### NCIDS Mobile Hero Image
* **Field Name:** field_mobile_hero
* **Label:** Mobile Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** no
* **Tooltip Text:** The tablet image for the NCIDS Hero component
* **Cardinality:** 1
* **Translatable:** No

_NOTE:_ Should we reuse this existing field_mobile_hero field from [Hero Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#mobile-banner)?

### NCIDS Tablet Hero Image
* **Field Name:** field_tablet_hero
* **Label:** Tablet Hero Image
* **Type:** image
  * Allow alt field
  * Disable Title field
  * Display should just be original image
* **Required:** Yes
* **Tooltip Text:** The tablet image for the NCIDS Hero component
* **Cardinality:** 1
* **Translatable:** No

_NOTE:_ Should we reuse this existing field_tablet_hero field from [Hero Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#tablet-banner)?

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
  * **Field Name:** field_primary_call_to_action_link (_existing field, if NCIDS Alternating Promo Block is created first_)
  * **Label:** Primary Call to Action Link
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

### Supporting Calls to Action
  * **Field Name:** field_supporting_calls_to_action
  * **Label:** Supporting Calls to Action
  * **Type:** Paragraph
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * ncids_call_to_action_strip
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The supporting calls to action to display.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

### Form Display Order
* Desktop Hero Image
* Mobile Hero Image
* Tablet Hero Image
* Tagline
* Primary Call to Action
* Supporting Calls to Action
