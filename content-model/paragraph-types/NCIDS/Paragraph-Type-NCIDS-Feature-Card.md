>**_NOTE:_** ❗❗This is a proposed change to be implemented in [Story: Build NCIDS Feature Card Row with Three Cards](https://github.com/NCIOCPL/cgov-digital-platform/issues/3492). This is not part of the system at this time.❗❗

A NCIDS Feature Card component, which includes an image, title, description. The title of the card is a link to the content.

NCIDS Feature Cards are placed inside of the [Cards field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Home-&-Landing-Page#landing-page-contents) of NCIDS Feature Card Rows.

There are three different types of cards:

- [NCIDS Internal Feature Card](#internal-feature-card)
- [NCIDS External Feature Card](#external-feature-card)
- [NCIDS Multimedia Card](#multimedia-card)


## NCIDS Internal Feature Card

### Properties
- **Display Name:** NCIDS Internal Feature Card
- **Machine-readable Name:** ncids_card_feature_internal
- **Description:** Feature content in a NCIDS card display. 

### Common Fields
- [Override Card Title](Common-Fields#override-card-title)
  - Optional
- [Override Card Description](Common-Fields#override-card-description)
  - Optional
- [Override Promotional Image](Common-Fields#override-promotional-image)
  - Optional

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
* **Tooltip Text:**
* **Cardinality:** 1
* **Translatable:** No

### Form Display
- Featured Item
- Override Card Title 
- Override Card Description 
- Override Promotional Image


## NCIDS External Feature Card

NOTE: This uses the same override fields as Internal Feature Cards to hopefully simplify templates used for the cards.

### Properties
* **Display Name:** NCIDS External Feature Card
* **Machine-readable Name:** ncids_card_feature_external
* **Description:** Featured external content in a card display.

### Common Fields
- [Promotional Image](Common-Fields#promotional-image)
  - Optional
- [Override Card Title](Common-Fields#override-card-title)
  - Required
- [Override Card Description](Common-Fields#override-card-description)
  - Optional

### Local Fields
#### Featured Item Url
* **Field Name:** field_featured_url (_existing field_)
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

### Properties 
* **Display Name:** NCIDS Multimedia Card
* **Machine-readable Name:** ncids_card_multimedia
* **Description:** Multimedia card with player.

### Common Fields
- [Promotional Image](Common-Fields#promotional-image) 
- [Override Card Title](Common-Fields#override-card-title)
- [Override Card Description](Common-Fields#override-card-description)

### Local Fields

#### Featured Media
* **Field Name:** field_featured_media (_existing field_)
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
