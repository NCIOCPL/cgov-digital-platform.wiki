An NCIDS 1-Imageless Card Group component displays an unlimited number of NCIDS Imageless Cards in a one column layout. 

NCIDS 1-Imageless Card Groups are placed inside the Contents field of Mini Landing Pages with the NCIDS style.

## Properties

- **Display Name**: NCIDS 1 Imageless Card Group
- **Machine-readable Name**: ncids_1_imageless_card_group
- **Description**: NCIDS 1-Imageless Card Group Component for Mini Landing Pages

### Allowable Contents

- NCIDS Imageless Card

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

### Cards

- **Field Name**: field_imageless_cards_unlimited
- **Label**: Imageless Cards
- **Type**: Paragraphs
  - Using Asymmetrical Translation Widget
  - **Allowed Types**:
    - NCIDS Imageless Cards
      - NCIDS Imageless Card Internal
      - NCIDS Imageless Card External
      - NCIDS Imageless Card Multimedia
- **Required**: Yes
- **Max Characters**: N/A
- **Tooltip Text**: There is no maximum number of Imageless Cards to be added to the Group.
- **Cardinality**: -1 (unlimited)
- **Translatable**: No

## Form Display Order

- Heading
- Heading Visibility
- Imageless Cards



is a card for featuring content on an NCIDS Mini Landing Page without an image to allow content editors to display featured content without needing a visual as well as improving user scroll depth. It uses familiar patterns to highlight important content while reducing ad-blindness.