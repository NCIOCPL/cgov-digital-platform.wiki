An NCIDS 3 Feature Card Row Optional Heading Display component, which displays three [NCIDS Feature Cards](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Paragraph-Type-NCIDS-Feature-Card) and has a required row heading with an option to hide the display of the row heading.

NCIDS 3 Feature Card Row Optional Heading Displays are placed inside the Landing Page Contents field of Mini Landing Pages with the NCIDS style.

## Properties

- **Display Name**: NCIDS 3 Feature Card Row Optional Heading Display
- **Machine-readable Name**: ncids_3_feature_card_row_opt_head
- **Description**: Container for displaying a row of 3 NCIDS feature cards with an option to not display the row heading

### Allowable Contents

- [NCIDS Feature Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
- [NCIDS Feature Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
- [NCIDS Feature Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)
- [Raw HTML Content](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)

## Fields

### Heading

- **Field Name**: field_feature_card_heading (reuse field from existing Feature Card Row)
- **Label**: Heading
- **Type**: Text
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: Displays above the row of cards. Used to concisely describe the featured content
- **Cardinality**: 1
- **Translatable**: No

### Heading Visibility

- **Field Name**: field_feature_card_heading_visibility
- **Label**: Heading Visibility
- **Type**: Dropdown
  - Visible (Default)
  - Screen Reader Only
- **Required**: Yes
- **Tooltip Text**: Display heading on page, or use only for screen readers.
- **Cardinality**: 1
- **Translatable**: No


### Cards

- **Field Name**: field_row_cards (reuse field from existing Feature Card Row)
- **Label**: Feature Cards
- **Type**: Paragraphs
  - Using Asymmetrical Translation Widget
  - **Allowed Types**:
    - NCIDS Feature Cards
      - [NCIDS Feature Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
      - [NCIDS Feature Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
      - [NCIDS Feature Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)
      - [Raw HTML Content](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Block-Type-Raw-HTML-Content-Blocks)
- **Required**: No
- **Max Characters**: N/A
- **Tooltip Text**: N/A
- **Cardinality**: 3
- **Translatable**: No

## Form Display Order

- Heading
- Heading Visibility
- Feature Cards