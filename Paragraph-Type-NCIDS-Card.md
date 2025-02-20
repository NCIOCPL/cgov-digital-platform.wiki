An NCIDS Card component, which includes an image, title, description. The title of the card is a link to the content.

NCIDS Cards are placed inside of the [Cards field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/paragraph-type-ncids-3-feature-card-row#cards) of NCIDS Feature Card Rows.

There are three different types of cards:

- [NCIDS Card Internal](#ncids-card-internal)
- [NCIDS Card External](#ncids-card-external)
- [NCIDS Card Multimedia](#ncids-card-multimedia)


## NCIDS Card Internal

### Properties
- **Display Name:** NCIDS Card Internal
- **Machine-readable Name:** ncids_card_internal
- **Description:** Featured internal content in an NCIDS card display. 

### Common Fields
- [Override Card Title](Common-Fields#override-card-title)
- [Override Card Description](Common-Fields#override-card-description)
- [Override Promotional Image](Common-Fields#override-promotional-image)

### Local Fields
#### Featured Item
* **Field Name:** field_featured_item (_existing field_)
* **Label:** Featured Item
* **Type:**  Entity Reference
  * Use Content Browser
  * **Allowed Types:**
    * Nodes - If we limit the types, then we will have issues with sub-profiles needing to control what is allowed. So we should NOT limit the Node type - then it will allow whatever types exist in the profile.
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** No

### Form Display
- Featured Item
- Override Card Title 
- Override Card Description 
- Override Promotional Image


## NCIDS Card External

NOTE: This uses the same override fields as Internal Cards to hopefully simplify templates used for the cards.

### Properties
* **Display Name:** NCIDS Card External
* **Machine-readable Name:** ncids_card_external
* **Description:** Featured external content in an NCIDS feature card display.

### Common Fields
- [Override Promotional Image](Common-Fields#override-promotional-image)
  - **Label:** Promotional Image
- [Override Card Title](Common-Fields#override-card-title)
  - **Label:** Card Title
  - **Required:** Yes 
- [Override Card Description](Common-Fields#override-card-description)
  - **Label:** Card Description

### Local Fields
#### Featured Item Url
* **Field Name:** field_featured_url (_existing field_)
* **Label:** Featured Item Url
* **Type:**  Text
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** Enter the full URL starting with https://
* **Cardinality:** 1
* **Translatable:** No

#### External Link Display
* **Field Name:** field_ext_link_display
* **Label:** External Link Display
* **Type:** Dropdown
  * **Options:** "Default" (default), "Force Display External Link Icon", and "Do Not Display External Link Icon"
* **Required:** No
* **Tooltip Text:** "Option for displaying the external link icon. DO NOT change the selection unless the external link is a government owned site."
* **Cardinality:** 1
* **Translatable:** No

### Form Display
- Featured Item URL
- External Link Display
- Card Title
- Card Description 
- Promotional Image



## NCIDS Card Multimedia

This is used for the multimedia feature card.

### Properties 
* **Display Name:** NCIDS Card Multimedia
* **Machine-readable Name:** ncids_card_multimedia
* **Description:** Featured media content in an NCIDS feature card display.

### Common Fields
- [Override Promotional Image](Common-Fields#override-promotional-image)
- [Override Card Title](Common-Fields#override-card-title)
- [Override Card Description](Common-Fields#override-card-description)

### Local Fields

#### Featured Media
* **Field Name:** field_featured_media (_existing field_)
* **Label:** Featured Media
* **Type:**  Entity Reference
* Use Content Browser
* **Allowed Types:**
  * Media:
    * cgov_infographic
    * cgov_file
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** N/A
* **Cardinality:** 1
* **Translatable:** No

#### Form Display
- Featured Media
- Override Card Title
- Override Card Description 
- Override Promotional Image