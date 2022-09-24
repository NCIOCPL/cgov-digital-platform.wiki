>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Call to Action Strip](https://github.com/NCIOCPL/cgov-digital-platform/issues/3487). This is not part of the system at this time.❗❗

Calls to Action can be placed:
- in the [Primary Call to Action field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Hero#primary-call-to-action-link) in NCIDS Hero components
- in [Call to Action Items field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-call-to-action-strip#call-to-action-items) in NCIDS Call to Action Strip components
- in [NCIDS Alternating Promo Block components](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-alternating-promo-block).

(**NOTE**: More will be added here as MVP2 components get requirements).

## Properties

There are three types of call to action:

* [Internal Call to Action](#internal-call-to-action) - internal content and display fields
* [External Call to Action](#external-call-to-action) - custom URL and display fields
* [Media Call to Action](#media-call-to-action) - internal media content (infographics, videos, etc.) and display fields


## Internal Call to Action

- **Display Name:** Internal Call to Action
- **Machine-readable Name:** ncids_internal_call_to_action
- **Description:** Call to Action link to internal content
- **Translatable:** No

### Local Fields

#### Internal Call to Action Link
- **Field Name:** field_internal_call_to_action_link :question::question::question:
- **Label:** Link
- **Type**: Entity Reference to Content :question::question::question:
  - Field Widget: Entity Browser field
- Selection Display: Rendered Entity using `Entity Browser Selected Entity`
- **Required:** Yes
- **Tooltip Text:** None
- **Cardinality:** 1
- **Translatable:** No

#### Call to Action Text
- **Field Name:** field_call_to_action_text
- **Label:** Call to Action Text
- **Type:** Text (plain)
- **Required:** Yes
  - Should this be required?
- **Max characters:** 50
- **Tooltip Text:** Text of the call to action pointing to the featured content.
- **Cardinality:** 1
- **Translatable:** No

_NOTE:_ Should we reuse the existing field_button_text field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-text)?

#### Call to Action Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_call_to_action_alt
- **Label:** Call to Action Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the call to action destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

_NOTE_: Should we reuse the existing field_button_alt field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-alt)?

#### Form Display
- Link
- Call to Action Text
- Call to Action Alt

## External Call to Action
- **Display Name:** External Call to Action
- **Machine-readable Name:** ncids_external_call_to_action
- **Description:** Call to Action link to external content
- **Translatable:** No

### Local Fields

#### External Call to Action Link

- **Field Name:** field_external_call_to_action_link
- **Label:** Link
- **Type**: Text (plain)
- **Required:** Yes
- **Tooltip Text:** Enter the full URL starting with https://
-  **Cardinality:** 1
- **Translatable:** :question::question:

#### Call to Action Text
- **Field Name:** field_call_to_action_text
- **Label:** Call to Action Text
- **Type:** Text (plain)
- **Required:** Yes
- **Max characters:** 50
- **Tooltip Text:** Text of the call to action pointing to the featured content.
- **Cardinality:** 1
- **Translatable:** No

_NOTE:_ Should we reuse the existing field_button_text field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-text)?

#### Call to Action Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_call_to_action_alt
- **Label:** Call to Action Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the call to action destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

_NOTE_: Should we reuse the existing field_button_alt field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-alt)?

#### Form Display
- Link
- Call to Action Text
- Call to Action Alt

## Media Call to Action

- **Display Name:** Media Call to Action
- **Machine-readable Name:** ncids_media_call_to_action
- **Description:** Call to Action link to media content

### Local Fields

#### Media Call to Action Link
- **Field Name:** field_media_call_to_action_link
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

#### Call to Action Text
- **Field Name:** field_call_to_action_text
- **Label:** Call to Action Text
- **Type:** Text (plain)
- **Required:** Yes
  - Should this be required?
- **Max characters:** 50
- **Tooltip Text:** Text of the call to action pointing to the featured content.
- **Cardinality:** 1
- **Translatable:** No

_NOTE:_ Should we reuse the existing field_button_text field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-text)?

#### Call to Action Alt Text

Should output "" when no alt text is entered
- **Field Name:** field_call_to_action_alt
- **Label:** Call to Action Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 125
- **Tooltip Text:** A description of the call to action destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No

_NOTE_: Should we reuse the existing field_button_alt field from [Borderless Full Width Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-Borderless-Full-Width-Card#button-alt)?

#### Form Display
- Link
- Call to Action Text
- Call to Action Alt
