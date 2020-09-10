**Cards can be used within paragraph containers, as well as inline in body copy.** 

- [Paragraph Types](#paragraph-types)
- [Card Types](#card-types)
- [Common Card Fields - Overrides](#common-card-fields---overrides)

## Card Types

There are four types of cards:

[Internal Promotional Card](#internal-promotional-card)

[External Promotional Card](#external-promotional-card)

[Multimedia Card](#multimedia-card)

## Internal Promotional Card
This is used for both Primary feature, Secondary feature and thumbnail cards to promote content from within the site. 

- **Display Name:** Promo Card
- **Machine-readable Name:** cgov_card_internal
- **Description:** Feature content in a card display. 

### Local Fields

- **Featured Item**
  * **Field Name:** field_featured_item
  * **Label:** Featured Item
  * **Type:**  Entity Reference
    * Use Content Browser
    * **Allowed Types:**
      * Nodes - If we limit the types, then we will have issues with sub-profiles needing to control what is allowed. So we should NOT limit the Node type - then it will allow whatever types exist in the profile.
  * **Required:** Yes
  * **Max characters:** N/A
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** No

### Common Fields

- [Override Card Title](#override-card-title)
- [Override Card Description](#override-card-description)
- [Override Promotional Image](#override-promotional-image)

### Form Display

- Featured Item
- Override Card Title 
- Override Card Description 
- Override Promotional Image. [[IS THIS THE SAME FROM CARDS TO LISTS?]]



## External Promotional Card

This is used for both Primary and Secondary feature cards to promote content outside of the web site.
NOTE: This uses the same override fields as above to hopefully simplify templates used for the cards.

* **Display Name:** External Promo Card
* **Machine-readable Name:** cgov_card_external
* **Description:** Featured external content in a card display.

### Common Fields

- [Promotional Image](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#promotional-image) 

### Local Fields

* **Card Title**
  * **Field Name:** field_override_card_title
  * **Label:** Card Title
  * **Type:** Text (plain)
  * **Required:** No
  * **Max characters:** 100
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** No
* **Card Description**
  * **Field Name:** field_override_card_description
  * **Label:** Card Description
  * **Type:**  Text (plain)
  * **Required:** No
  * **Max characters:** 255
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** No
* **Featured Item Url**
  * **Field Name:** field_featured_url
  * **Label:** Featured Item Url
  * **Type:**  Text
  * **Required:** Yes
  * **Max characters:** N/A
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** No

### Form Display

- Featured Item URL
- Card Title
- Card Description 
- Promotional Image



## Multimedia Card

This is used for the multimedia card.

* **Display Name:** Multimedia Card
* **Machine-readable Name:** cgov_card_multimedia
* **Description:** Multimedia card with player.

### Local Fields

**Featured Media**

* **Field Name:** field_featured_media
* **Label:** Featured Media
* **Type:**  Entity Reference
  * Use Content Browser
  * **Allowed Types:**
    * Media - This should only be the core media types that have pages.
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

#### Form Display

- Featured Media



### Media Link Title Display Rules

Media items display mostly the same ways as the internal and external links, the difference is that the title contains information about the media type or file information.

All titles are either the Name of the media item, or the Override Title. 

Only the title portion of the link is clickable and responds to hover - the media type does not. 

#### Infographic

**English** 

```
<Infographic Title> (Infographic)
```

**Spanish**

```
<Infographic Title> (Infografía)
```

### Video

**English** 

```
<Video Title> (Video)
```

 **Spanish**

```
<Video Title> (Video)
```

### Files

**English and Spanish**

```
<File Title> (<icon or filetype>) (<Size> <unit>)
```

- Like with other media types, the title is the clickable link (icon and size are not included in the link)
- If the file is .html or .htm then the title displays only as `<File Title>`
- Only these icons are available for display - any other extensions show as . (and have no icon)
  - pdf
  - MS Word (.doc and .docx)
  - MS Excel (.xls and .xlsx)
  - MS Powerpoint (.ppt and .pptx)
  - mobi
  - epub
  - exe
  - txt
- For the file size, use these rules
  - Round the file size to the nearest integer.
  - Display the file size in bytes if the file size is less than 1 KB.
  - Display the file size in KB if the file size is less than 1 MB.
  - Display the file size in MB if the file size is more than 1 MB.



## Common Fields - Overrides

- [Override Card Title](Common-Fields#override-card-title)
- [Override Card Description](Common-Fields#override-card-description)


* **Field Name:** field_override_card_title
* **Label:** Override Card Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 100
* **Tooltip Text:** Used to override the page's card title. Leave blank if no need to override.
* **Cardinality:** 1
* **Translatable:** No

### **Override Card Description**

* **Field Name:** field_override_card_description
* **Label:** Override Card Description
* **Type:**  Text (plain)
* **Required:** No
* **Max characters:** 255
* **Tooltip Text:** Used to override the page's card description. Leave blank if no need to override.
* **Cardinality:** 1
* **Translatable:** No

### **Override Promotional Image**

* **Field Name:** field_override_image_promotional
* **Label:** Promotional Image
* **Type:** Entity Reference
  * Image Browser 
  * Display mode: Thumbnail
* **Required:** None
* **Tooltip Text:** None
* **Cardinality:** 1
* **Translatable:** No