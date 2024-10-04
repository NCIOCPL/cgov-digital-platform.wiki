An NCIDS Image component is an image and its caption which is to be added in the 2 Column Layout on Mini Landing Pages.

## Properties

- **Display Name**: NCIDS Image
- **Machine-readable Name**: ncids_image
- **Description**: Image and caption to be displayed on Mini Landing Page

### Fields

#### Image Aspect Ratio
* **Field Name:** field_image_aspect_ratio
* **Label:** Image Aspect Ratio
* **Type:** Dropdown
  * 1:1 (value: aspect_ratio_1_1)
  * 4:3 (value: aspect_ratio_4_3)
  * 16:9 (value: aspect_ratio_16_9)
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** Sets the aspect ratio for the image at 1:1, 4:3, or 16:9.
* Cardinality: 1
* Translatable: No

#### Promotional Image
- **Name**: Promotional Image
- **Field Name**: field_override_image_promotional (reuse??)
- **Label**: Promotional Image
- **Type**: Entity Reference
  - Image Browser
  - Display mode: Thumbnail
- **Required**: Yes
- **Tooltip Text**: Image with caption to be added to the 2 Column Layout
- **Cardinality**: 1
- **Translatable**: No

### Form Display
- Image Aspect Ratio
- Promotional Image