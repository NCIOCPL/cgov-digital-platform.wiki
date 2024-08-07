An NCIDS Flag Card Group component is a card for featuring content on an NCIDS Mini Landing Page which moves the image to the side to improve user scroll depth, it uses familiar patterns to highlight important content while reducing ad-blindness, and they incorporate images to break up content which improves users' ability to scan the page.

NCIDS Flag Card Groups are placed inside the Contents field of Mini Landing Pages with the NCIDS style.

## Properties

- **Display Name**: NCIDS Flag Card Group
- **Machine-readable Name**: ncids_flag_card_group
- **Description**: NCIDS Flag Card Group Component for Mini Landing Pages

### NCIDS Flag Card Group Component Styles
- None

### Allowable Contents

- [NCIDS Flag Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
- [NCIDS Flag Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
- [NCIDS Flag Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)

## Fields

### Heading

- **Field Name**: field_feature_card_heading (reuse field from existing Feature Card Row)
- **Label**: Heading
- **Type**: Text
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: Displays above the group of cards. Used to concisely describe the featured content.
- **Cardinality**: 1
- **Translatable**: No

### Heading Visibility

- **Field Name**: field_heading_visibility (reuse field from existing Feature Card Row)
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
- **Label**: Flag Cards
- **Type**: Paragraphs
  - Using Asymmetrical Translation Widget
  - **Allowed Types**:
    - NCIDS Feature Cards
      - [NCIDS Flag Card Internal (ncids_card_feature_internal)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-internal)
      - [NCIDS Flag Card External (ncids_card_feature_external)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-external)
      - [NCIDS Flag Card Multimedia (ncids_card_feature_multimedia)](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-feature-card#ncids-feature-card-multimedia)
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: There is no maximum number of Flag Cards to be added to the Group.
- **Cardinality**: 2
- **Translatable**: No

## Form Display Order

- Heading
- Heading Visibility
- Flag Cards