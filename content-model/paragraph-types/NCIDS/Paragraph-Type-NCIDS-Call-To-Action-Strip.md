>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Build: NCIDS Call to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/issues/3487). This is not part of the system at this time.❗❗

A NCIDS Call to Action Strip component, which displays three [NCIDS Link Buttons](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-link-buttons).

Call to Action Strip components can be placed:
- in the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) on Home and Landing Pages with the NCIDS Style
- in the [Supporting Calls to Action](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-hero#supporting-calls-to-action) on NCIDS Hero components

## Properties

* **Display Name:** NCIDS Call to Action Strip
* **Machine-readable Name:** ncids_call_to_action_strip
* **Description:** Feature a strip with three calls to action on NCIDS Home and Landing Pages.

### Call to Action Links Allowed Paragraphs
* [Link Button Internal](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-link-button#ncids-link-button-internal)
* [Link Button External](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-link-button#ncids-link-button-external)

## Fields

### Links
  * **Field Name:** field_link_buttons (reuse from Guide Card with Image and Description)
  * **Label:** Links
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * ncids_link_button_internal
      * ncids_link_button_external
  * **Required:** Yes
  * **Max characters:** N/A
  * **Tooltip Text:** The link buttons to display.
  * **Cardinality:** 3
  * **Translatable:** Yes
