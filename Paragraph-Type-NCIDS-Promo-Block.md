>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Promo Block (Dark)](https://github.com/NCIOCPL/cgov-digital-platform/issues/3490). This is not part of the system at this time.❗❗

A NCIDS Promo Block <Internal or External> which includes a link (internal or external), image, title, description, button text, and button alt text.

NCIDS Promo Blocks are placed inside of the [Landing Page Contents field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of Home and Landing pages with the NCIDS Style.

## Component Properties

There are two types of NCIDS Promo Block:

* [NCIDS Promo Block Internal](#internal-promo-block) - internal content and display fields
* [NCIDS Promo Block External](#external-promo-block) - custom URL and display fields

Both of these types include a theme, image position, link (internal or external), image override, title override, description override, and button text.

## Component Styles
- Theme: Dark or Light
- Image Position: Left or Right

## Internal Promo Block
- **Display Name:** NCIDS Promo Block Internal
- **Machine-readable Name:** ncids_promo_block_internal
- **Description:** NCIDS Promo Block Internal with Image Component for Home and Landing Pages

### Common Fields
- [Override Title](Common-Fields#override-title)
- [Override Description](Common-Fields#override-description)
- [Override Promotional Image](Common-Fields#override-promotional-image)
- [NCIDS Theme](Common-Fields#) **TO DO**
#### Theme
- **Field Name:** field_ncids_theme
- **Label:** Theme
- **Type:** Dropdown
    - Dark
    - Light
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Changes the background color of the promo block.
- **Cardinality:** 1
- **Translatable:** No

### Local Fields

#### Image Position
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

#### Internal Link
- **Field Name:** field_internal_link (_existing field_)
- **Label:** Link
- **Type**: Entity Reference to Content
  - Field Widget: Entity Browser field
- Selection Display: Rendered Entity using `Entity Browser Selected Entity`
- **Required:** Yes
- **Tooltip Text:** None
- **Cardinality:** 1
- **Translatable:** No

#### Button Text
- **Field Name:** field_button_text (_existing field_)
- **Label:** Button Text
- **Type:** Text (plain)
- **Required:** Yes
- **Max characters:** 50
- **Tooltip Text:** Text of the button pointing to the featured content.
- **Cardinality:** 1
- **Translatable:** No

#### Button Alt Text
- **Field Name:** field_button_alt (_existing field_)
- **Label:** Button Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 255
- **Tooltip Text:** A description of the link destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No
- _NOTE:_ Should output "" when no alt text is entered

### Form Display Order
* Theme
* Image Position
* Internal Link
* Override Title
* Override Description
* Override Promotional Image
* Button Text
* Button Alt Text



## External Promo Block
- **Display Name:** NCIDS Promo Block External
- **Machine-readable Name:** ncids_promo_block_external
- **Description:** NCIDS External Promo Block Component for Home and Landing Pages

### Common Fields
- [Title](Common-Fields#override-title)
  - _NOTE:_ This field is required on external items.
- [Description](Common-Fields#override-description)
  - _NOTE:_ This field is optional on external items.
- [Promotional Image](Common-Fields#override-promotional-image)
  - _NOTE:_ This field is required on external items.
- [NCIDS Theme](Common-Fields#) **TO DO**
#### Theme
- **Field Name:** field_ncids_theme
- **Label:** Theme
- **Type:** Dropdown
    - Dark
    - Light
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Changes the background color of the promo block.
- **Cardinality:** 1
- **Translatable:** No

### Local Fields

#### Image Position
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

#### External Link
- **Field Name:** field_external_link (_existing field_)
- **Label:** Link
- **Type**: Text field
- **Required:** Yes
- **Tooltip Text:** 
-  **Cardinality:** 1
- **Translatable:** :question::question:

#### Button Text
- **Field Name:** field_button_text (_existing field_)
- **Label:** Button Text
- **Type:** Text (plain)
- **Required:** Yes
- **Max characters:** 50
- **Tooltip Text:** Text of the button pointing to the featured content.
- **Cardinality:** 1
- **Translatable:** No

#### Button Alt Text
- **Field Name:** field_button_alt (_existing field_)
- **Label:** Button Alt Text
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 255
- **Tooltip Text:** A description of the link destination for use by screen readers. Suggest using the title of the destination page.
- **Cardinality:** 1
- **Translatable:** No
- _NOTE:_ Should output "" when no alt text is entered

### Form Display Order
* Theme
* Image Position
* External Link
* Title
* Description
* Promotional Image
* Button Text
* Button Alt Text
