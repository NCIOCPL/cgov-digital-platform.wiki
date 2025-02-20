NCIDS Link Buttons can be placed:
- in the [Primary Link field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Hero#primary-call-to-action-link) in NCIDS Hero components
- in [Links field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action-strip#call-to-action-items) in NCIDS Call to Action Strip components
- in the [Links field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Guide-Card-with-Image-and-Description#links) in NCIDS Guide Card with Image and Description components

(**NOTE**: More will be added here as MVP2 components get requirements).

## Properties

There are three types of call to action:

* [Link Button Internal](#link-button-internal) - internal content and display fields
* [Link Button External](#link-button-external) - custom URL and display fields


## NCIDS Link Button Internal

- **Display Name:** NCIDS Link Button Internal
- **Machine-readable Name:** ncids_link_button_internal
- **Description:** Button linking to internal content.
- **Translatable:** No

### Local Fields

#### Internal Link
- **Field Name:** field_internal_link
- **Label:** Internal Link
- **Type**: Entity Reference to Content
  - Field Widget: Entity Browser field
- Selection Display: Rendered Entity using `Entity Browser Selected Entity`
- **Required:** Yes
- **Tooltip Text:** None
- **Cardinality:** 1
- **Translatable:** 

#### Override Link Button Title
- **Field Name:** field_button_text (_existing field from borderless card_ - reuses an existing field; easier for developers to identify the correct field; has the correct character limit)
- **Label:** Override Link Button Title
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 100
- **Tooltip Text:** If left blank, pages' card title will display. If no card title, pages' browser title will display instead.
- **Cardinality:** 1
- **Translatable:** No

#### Button Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_button_alt (_existing field from borderless card_)
- **Label:** Link Button Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the link button destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

#### Form Display
- Link
- Override Link Button Title
- Link Button Alt Text

## NCIDS Link Button External
- **Display Name:** NCIDS Link Button External
- **Machine-readable Name:** ncids_link_button_external
- **Description:** Button linking to external content.
- **Translatable:** No

### Local Fields

#### External Link
- **Field Name:** field_external_link
- **Label:** Link
- **Type**: Text (plain)
- **Required:** Yes
- **Tooltip Text:** Enter the full URL starting with https://
-  **Cardinality:** 1
- **Translatable:** No

#### External Link Display
* **Field Name:** field_ext_link_display (reuse from NCIDS Card External)
* **Label:** External Link Display
* **Type:** Dropdown
  * **Options:** "Default" (default), "Force Display External Link Icon", and "Do Not Display External Link Icon"
* **Required:** No
* **Tooltip Text:** "Option for displaying the external link icon. DO NOT change the selection unless the external link is a government owned site."
* **Cardinality:** 1
* **Translatable:** No


#### Link Button Title
- **Field Name:** field_button_text (_existing field from borderless card_ - reuses an existing field; easier for developers to identify the correct field; has the correct character limit)
- **Label:** Link Button Title
- **Type:** Text (plain)
- **Required:** Yes
- **Max characters:t** 100
- **Tooltip Text:** Title of link destination.
- **Cardinality:** 1
- **Translatable:** No

#### Button Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_button_alt (_existing field from borderless card_)
- **Label:** Button Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the call to action destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

#### Form Display
- Link
- External Link Display
- Link Button Title
- Link Button Alt Text