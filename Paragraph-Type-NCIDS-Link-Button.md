>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Call to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/issues/3487). This is not part of the system at this time.❗❗

NCIDS Link Buttons can be placed:
- in the [Primary Link field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Hero#primary-call-to-action-link) in NCIDS Hero components
- in [Links field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action-strip#call-to-action-items) in NCIDS Call to Action Strip components
- in the [Links field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Guide-Card-with-Image-and-Description#links) in NCIDS Guide Card with Image and Description components

(**NOTE**: More will be added here as MVP2 components get requirements).

## Properties

There are three types of call to action:

* [Link Button Internal](#link-button-internal) - internal content and display fields
* [Link Button External](#link-button-external) - custom URL and display fields
* [Link Button Media](#link-button-media) - internal media content (infographics, videos, etc.) and display fields


## NCIDS Link Button Internal

- **Display Name:** NCIDS Link Button Internal
- **Machine-readable Name:** ncids_link_button_internal
- **Description:** Button linking to internal content.
- **Translatable:** No

### Local Fields

#### Internal Link
- **Field Name:** field_internal_link
- **Label:** Link
- **Type**: Entity Reference to Content
  - Field Widget: Entity Browser field
- Selection Display: Rendered Entity using `Entity Browser Selected Entity`
- **Required:** Yes
- **Tooltip Text:** None
- **Cardinality:** 1
- **Translatable:** No

#### Button Text
- **Field Name:** field_button_text (_existing field from borderless card_)
- **Label:** Button Text
- **Type:** Text (plain)
- **Required:** Yes
  - Should this be required?
- **Max characters:** 50
- **Tooltip Text:** Text of the button linking to the featured content.
- **Cardinality:** 1
- **Translatable:** No

#### Button Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_button_alt (_existing field from borderless card_)
- **Label:** Button Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the link button destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

#### Form Display
- Link
- Button Text
- Button Alt Text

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
- **Translatable:** :question::question:

#### Button Text
- **Field Name:** field_button_text (_existing field from borderless card_)
- **Label:** Button Text
- **Type:** Text (plain)
- **Required:** Yes
- **Max characters:** 50
- **Tooltip Text:** Text of the button linking to the featured content.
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
- Button Text
- Button Alt

## NCIDS Link Button Media

- **Display Name:** NCIDS Link Button Media
- **Machine-readable Name:** ncids_link_button_media
- **Description:** Button linking to media content.

### Local Fields

#### Media Link
- **Field Name:** field_media_link
- **Label:** Link
- **Type**: Entity Reference to Media
- Field Widget: Entity Browser field
  - Use Media Browser (NOTE: Images show for now - just deal with it.)
  - Selection Display: Rendered Entity using `Entity Browser Selected Entity`
  - Allowed Bundles:
    - cgov_video
    - cgov_file
    - cgov_infographic
- **Required:** yes
- **Tooltip Text:** None
- **Cardinality:** 1
- **Translatable:** No

#### Button Text
- **Field Name:** field_button_text (_existing field from borderless card_)
- **Label:** Button Text
- **Type:** Text (plain)
- **Required:** Yes
  - Should this be required?
- **Max characters:** 50
- **Tooltip Text:** Text of the call to action pointing to the featured content.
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
- Button Text
- Button Alt Text
