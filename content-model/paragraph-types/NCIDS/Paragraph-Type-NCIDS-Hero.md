>**_NOTE:_** ❗❗This is a proposed change to be implemented in https://github.com/NCIOCPL/cgov-digital-platform/issues/XXX. This is not part of the system at this time.❗❗

A NCIDS Hero component, which includes an image, tagline, and optional primary call to action and secondary calls to action.

## Properties

* **Display Name:** NCIDS Hero
* **Machine-readable Name:** ncids_hero
* **Description:** NCIDS Hero Component for Home and Landing Pages

### NCIDS Hero Component Styles

- Hero with Tagline
- Hero with Primary Call to Action 
- Hero with Primary and Secondary Calls to Action


## Fields
- field_desktop_hero
- field_mobile_hero
- field_tablet_hero
- field_tagline
- field_primary_call_to_action
- field_secondary_calls_to_action
- 

### Desktop Hero Image
Use existing [Desktop Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#desktop-banner) field.

### Mobile Hero Image
Use existing [Mobile Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#mobile-banner) field.
NOTE: This field will be required on this paragraph type.

### Tablet Hero Image
Use existing [Desktop Banner](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#tablet-banner) field.
NOTE: This field will be required on this paragraph type.

### Tagline
Use existing [Tagline](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Hero-Banner#tagline) field.

### Primary Call to Action Link
  * **Field Name:** field_primary_call_to_action
  * **Label:** Primary Call to Action Link
  * **Type:** Paragraph
    * **Allowed Types:**
      * ncids_internal_link
      * _external_link
      * cgov_media_link
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The primary call to action to display.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

### Secondary Calls to Action
  * **Field Name:** field_secondary_calls_to_action
  * **Label:** Secondary Calls to Action
  * **Type:** Paragraph
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * field_call_to_action_strip
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The secondary calls to action to display.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

## Form Display Order
* Desktop Hero Image
* Mobile Hero Image
* Tablet Hero Image
* Tagline
* Primary Call to Action
* Secondary Calls to Action
