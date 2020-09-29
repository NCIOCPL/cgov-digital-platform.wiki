The Borderless Full-Width Card presents a single piece of content with title, text, image, and button.  

## Properties

* **Display Name:** Borderless Full-Width Card
* **Machine-readable Name:** cgov_card_borderless
* **Description:** Full width feature card with a button.

### Allowed Contents

- Internal content only

### Image

Image pulls 1:1 crop of associated image or override

## Fields

### Common Fields

- [Override Card Title](Common-Fields#override-card-title)
- [Override Promotional Image](Common-Fields#override-promotional-image)

### Featured Item

* **Field Name:** field_featured_item
* **Label:** Featured Item
* **Type:**  Entity Reference
  * Use Content Browser
  * **Allowed Types:** 
    * [Internal Cards](paragraph-type-cards#internal-promotional-card)
    * Nodes - If we limit the types, then we will have issues with sub-profiles needing to control what is allowed. So we should NOT limit the Node type - then it will allow whatever types exist in the profile.
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:**
* **Cardinality:** 1
* **Translatable:** No

### Longer Override Card Description

- **Field Name:** field_override_card_longer_description
- **Label:** Longer Override Card Description
- **Type:** Text (plain)
- **Required:** No
- **Max characters:** 500
- **Tooltip Text:** Used to override the page’s card description. Leave blank if no need to override.
- **Cardinality:** 1
- **Translatable:** No

### Button Text

* **Field Name:** field_button_text
* **Label:** Button Text
* **Type:**  Text (plain)
* **Required:** Yes
* **Max characters:** 50
* **Tooltip Text:** Text of the button pointing to the featured content.
* **Cardinality:** 1
* **Translatable:** No

### Button Alt Text

Should output "" when no alt text is not entered

* **Field Name:** field_button_alt
* **Label:** Button Alt Text
* **Type:**  Text (plain)
* **Required:** No
* **Max characters:** 125
* **Tooltip Text:** A description of the link destination for use by screen readers. Suggest using the title of the destination page.
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order

* Featured Item
* Override Card Title
* Longer Override Card Description
* Promotional Image
* Button Text
* Button Alt Text

## Notes

Created a "longer override description" to allow for more characters than a standard override text. 