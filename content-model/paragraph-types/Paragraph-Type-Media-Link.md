- [Paragraph Types](#paragraph-types)
- [Properties](#properties)
- [Internal Link](#internal-link)
- [External Link](#external-link)
- [Media Link](#media-link)
- [Common Link Fields - Overrides](#common-link-fields---overrides)

## Paragraph Type
* **Display Name:** Media Link
* **Machine-readable Name:** cgov_media_link
* **Description:** Link to media content for Lists.
* **Translatable:** No

### Common Fields
* [Override Title](Paragraph-Type-List#override-title)
* [Override Description](Paragraph-Type-List#override-description)
* [Override Promo Image](Paragraph-Type-List#override-promotional-image)

### Local Fields
  * **Media Link**
    * **Field Name:** field_media_link
    * **Label:** Link
    * **Type:** Entity Reference to Media
      * Field Widget: Entity Browser field
        * Use Media Browser
          * NOTE: Images show for now - just deal with it.
        * Selection Display: Rendered Entity using `Entity Browser Selected Entity`
    * **Required:** yes
    * **Tooltip Text:** **LINDSAY**
    * **Cardinality:** 1
    * **Translatable:** No

## Title Display Rules
Media items display mostly the same ways as the internal and external links, the difference is that the title contains information about the media type or file information.

### Infographic
* Title for the link displays as `<Infographic Title> (Infographic)` for english or `<Infographic Title> (Infografía)` for spanish
  * Infographic title is either the override title or the Infographic's name
* Only the title is clickable

### Video
* Title for the link displays as  `<Video Title> (Video)` for english or `<Video Title> (Video)` for spanish
  * Video title is either the override title or the Video's name
* Only the title is clickable

### Files should display as
* Title for the link displays as `<File Title> (<icon or filetype>) (<Size> <unit>)`
  * File title is either the override title or the file's name
  * File title is the clickable link (icon and size are not included in the link)
  * If the file is .html or .htm we then the title displays only as `<File Title>` 
  * Only these icons are available for display   
    * pdf
    * MS Word (.doc and .docx)
    * MS Excel (.xls and .xlsx)
    * MS Powerpoint (.ppt and .pptx)
    * mobi
    * epub
    * exe
    * txt
    * any other extensions show as .<ext> (and have no icon)
    * if the file
  * For the file size, use these rules:
    * Round the file size to the nearest integer.
    * Display the file size in bytes if the file size is less than 1 KB.
    * Display the file size in KB if the file size is less than 1 MB.
    * Display the file size in MB if the file size is more than 1 MB.

## Form Display
