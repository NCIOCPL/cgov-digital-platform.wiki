>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Build: NCIDS Call to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/issues/3487). This is not part of the system at this time.❗❗

A NCIDS Call to Action Strip component, which displays three [NCIDS Calls to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action).

Call to Action Strip components can be placed:
- in the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) on Home and Landing Pages with the NCIDS Style
- in the [Secondary Calls to Action field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Hero) on NCIDS Hero components

## Properties

* **Display Name:** NCIDS Call to Action Strip
* **Machine-readable Name:** ncids_call_to_action_strip
* **Description:** NCIDS Call to Action Strip Component for Home and Landing Pages

### Call to Action Items Allowed Paragraphs
* [Internal Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action#internal-call-to-action)
* [External Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action#external-call-to-action)
* [Media Call to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action#media-call-to-action)

## Fields

### Call to Action Strip Theme

- **Field Name:** field_call_to_action_strip_theme
- **Label:** Call to Action Strip Theme
- **Type:** Dropdown
    - Dark
    - Light
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Changes the background color of the call to action strip.
- **Cardinality:** 1
- **Translatable:** No

### Call to Action Items
  * **Field Name:** field_call_to_action_items
  * **Label:** Call to Action Items
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * ncids_internal_call_to_action
      * ncids_external_call_to_action
      * ncids_media_call_to_action
  * **Required:** Yes
  * **Max characters:** N/A
  * **Tooltip Text:** Call to action items for the NCIDS Call to Action Strip.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

### Form Display
- Call to Action Strip Theme
- Call to Action Items