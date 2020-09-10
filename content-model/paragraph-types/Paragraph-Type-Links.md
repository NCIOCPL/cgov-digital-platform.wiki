- [Paragraph Types](#paragraph-types)
- [Properties](#properties)
- [Internal Link](#internal-link)
- [External Link](#external-link)
- [Media Link](#media-link)
- [Common Link Fields - Overrides](#common-link-fields---overrides)

## Paragraph Types

* **Display Name:** varies
* **Machine-readable Name:** varies
* **Description:** Link items can be added to Lists, Related Resources Field, CTHP More Info Field, Cancer Research Pages



## Properties

There are three types of links:

[Internal Link](#internal-link) - pulling content from within the site

[External Link](#external-link) - custom URL and display fields

[Media link](#media-link) - pulls internal media content (infographics, videos, etc.)

All of the links have the option to [override](#common-link-fields---overrides) the default properties, if they exist.



## Internal Link

- **Display Name:** Internal Link
- **Machine-readable Name:** cgov_internal_link
- **Description:** Link to internal content
- **Translatable:** No

### Common Fields

- [Override Title](#override-title)
- [Override Description](#override-description)
- [Override Promotional Image](#override-promotional-image)


### Local Fields

**Internal Link**

- **Field Name:** field_media_link [????]

- **Label:** Link

- **Type**: Entity Reference to Content [??????]
  - Field Widget: Entity Browser field
- Selection Display: Rendered Entity using `Entity Browser Selected Entity`

- **Required:** Yes

- **Tooltip Text:** None

- **Cardinality:** 1

- **Translatable:** No

#### Form Display

- Link
- Override Title 
- Override List Description 
- Override Promotional Image



## External Link

- **Display Name:** External Link
- **Machine-readable Name:** cgov_external_link
- **Description:** Link to external content
- **Translatable:** No

### Common Fields

- [Promotional Image](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#promotional-image) 

### Local Fields

#### Link

- **Field Name:** field_external_link [??????]

- **Label:** Link

- **Type**: URL field [??????]

- **Required:** Yes

- **Tooltip Text:** Start typing the title of a piece of content to select it. You can also enter an internal path such as */node/add* or an external URL such as *http://example.com*. Enter *<front>* to link to the front page.  [IS THIS RIGHT? WHY WOULD YOU TYPE AHEAD FOR THIS?]

- **Cardinality:** 1

- **Translatable:** ??

#### Title

- **Field Name:** ???
- **Label:** Title 
- **Type**: Plain text 
- **Required:** Yes
- **Max characters:** ???
- **Tooltip Text:** None
- **Cardinality:** 1 
- **Translatable:** ??

#### List Description

- **Field Name:** ???
- **Label:** List Description 
- **Type**: Plain text 
- **Required:** No
- **Max characters:** ???
- **Tooltip Text:** Description used in lists.
- **Cardinality:** 1 
- **Translatable:** ??



#### Form Display

- Link
- Title 
- List Description 
- Promotional Image



## Media Link

- **Display Name:** Media Link
- **Machine-readable Name:** cgov_media_link
- **Description:** Link to media content for Lists.

### Common Fields

- [Override Title](#override-title)
- [Override Description](#override-description)
- [Override Promotional Image](#override-promotional-image)

### Local Fields

#### Media Link

- **Field Name:** field_media_link

- **Label:** Link

- **Type**: Entity Reference to Media
- Field Widget: Entity Browser field
  - Use Media Browser (NOTE: Images show for now - just deal with it.)

  - Selection Display: Rendered Entity using `Entity Browser Selected Entity`

- **Required:** yes

- **Tooltip Text:** None

- **Cardinality:** 1

- **Translatable:** No



#### Form Display

- Link
- Override Title 
- Override List Description 
- Override Promotional Image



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







## Common Link Fields - Overrides

### Override Title

* **Field Name:** field_override_title
* **Label:** Override Title
* **Type:** text plain, string
* **Required:** No
* **Tooltip Text:** None
* **Cardinality:** 1
* **Translatable:** No

### **Override Description**

* **Field Name:** field_override_description
* **Label:** Override Description
* **Type:** text plain, long
* **Required:** no
* **Tooltip Text:** Override description used in lists.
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

