An NCIDS Imageless Card Group component displays an unlimited number of [NCIDS Imageless Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card) in a one, two, or three column layout. 

NCIDS Imageless Card Groups are placed inside the Contents field of Mini Landing Pages with the NCIDS style.

## Properties

- **Display Name**: NCIDS Imageless Card Group
- **Machine-readable Name**: ncids_imageless_card_group
- **Description**: NCIDS Imageless Card Group Component for Mini Landing Pages

### Allowable Contents

- [NCIDS Imageless Card](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card)

## Fields

### Heading

- **Field Name**: field_imageless_card_heading (Or should we reuse the optional heading from Feature Card Row?)
- **Label**: Heading
- **Type**: Text
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: Displays above the group of cards. Used to concisely describe the featured content.
- **Cardinality**: 1
- **Translatable**: No

### Heading Visibility

- **Field Name**: field_heading_visibility (reuse field form existing Feature Card Row)
- **Label**: Heading Visibility
- **Type**: Dropdown
  - Visible (Default)
  - Screen Reader Only
- **Required**: Yes
- **Tooltip Text**: Display heading on page, or use only for screen readers.
- **Cardinality**: 1
- **Translatable**: No

### Card Layout Display

- **Field Name**: field_card_layout_display
- **Label**: Card Layout Display
- **Type**: Dropdown
  - 1 Column
  - 2 Column
  - 3 Column (Default)
- **Required**: Yes
- **Tooltip Text**: Select the number of columns for the cards to be displayed.
- **Cardinality**: 1
- **Translatable**: No

### Cards

- **Field Name**: field_imageless_cards_unlimited
- **Label**: Imageless Cards
- **Type**: Paragraphs
  - Using Asymmetrical Translation Widget
  - **Allowed Types**:
    - [NCIDS Imageless Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card)
      - [NCIDS Imageless Card Internal](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card#ncids-imageless-card-internal)
      - [NCIDS Imageless Card External](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card#ncids-imageless-card-external)
      - [NCIDS Imageless Card Multimedia](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Imageless-Card#ncids-imageless-card-multimedia)
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: There is no maximum number of Imageless Cards to be added to the Group.
- **Cardinality**: -1 (unlimited)
- **Translatable**: No

## Form Display Order

- Heading
- Heading Visibility
- Card Layout Display
- Imageless Cards