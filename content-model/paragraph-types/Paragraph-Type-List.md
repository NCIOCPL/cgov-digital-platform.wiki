# List Type Information
## Paragraph Type
* **Display Name:** List
* **Machine-readable Name:** cgov_list
* **Description:** Managed List of Links.

## Fields
* **Fields**
  * **List Title**
  * **List Style**
  * **List Items**

### List Title
* **Field Name:** field_list_title
* **Label:** Title
* **Type:** Text (plain)
* Not required
* **Max Characters:** 255
* **Tooltip Text:** The title of this list.
* **Cardinality:** 1
* **Translatable:** Yes

### List Style
- **Field Name:** field_list_item_style
- **Label:** List Item Style
- **Type**: Dropdown
  - Compact (value: `list_item_title`)
  - Title and Description (value: `list_item_title_desc`)
  - Title, Description, and Image (value: `list_item_title_desc_image`)
  * NOTE: This comes from `cgov_list_allowed_values_function` defined in `cgov_list.module`
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Select the styling for each list item.
- **Cardinality:** 1
- **Translatable:** No

### List Items
  * **Field Name:** field_list_items
  * **Label:** List Items
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * cgov_internal_link
      * cgov_external_link
      * cgov_media_link
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The list items for this list.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

## Form Display

# Common List Item Fields
## Override Title
* **Field Name:** field_override_title
* **Label:** Override Title
* **Type:** text plain, string
* **Required:** no
* **Tooltip Text:** **LINDSAY**
* **Cardinality:** 1
* **Translatable:** No

## **Override Description**
* **Field Name:** field_override_description
* **Label:** Override Description
* **Type:** text plain, long
* **Required:** no
* **Tooltip Text:** **LINDSAY**
* **Cardinality:** 1
* **Translatable:** No

## **Override Promotional Image**
* **Field Name:** field_override_image_promotional
* **Label:** 'Promotional Image'
* **Type:** Entity Reference
  * Image Browser 
  * Display mode: Thumbnail
* **Required:** no
* **Tooltip Text:** **LINDSAY**
* **Cardinality:** 1
* **Translatable:** No

