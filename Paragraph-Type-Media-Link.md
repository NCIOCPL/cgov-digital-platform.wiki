## Paragraph Type
* **Display Name:** Media Link
* **Machine-readable Name:** cgov_media_link
* **Description:** Link to media content.
* **Fields**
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

## Display Rules
"The system shall display the Best Bets results with the content type after the page title in parentheses for the following content types that appear in results:
- Infographic
- Video
- Video Carousel"
"The system shall display the media types in spanish if the list is on the spanish version of cancer.gov:
- Infographic (text to be displayed is ""Infografía"")
- Video (text to be displayed is ""Video"")
- Video Carousel - (text to be displayed is ""Lista de reproducción de videos"")"
The system shall display the media type in the language of the content page it is on (i.e. if a spanish infographic is added to an english list page, the media type should appear in English).
The system shall not display the media type as part of the list item title link.
The system shall display the file size, and an icon if a selected list item is a file content type
"The system shall determine which icon to display based on the file type. Files that will have icons are:  
- pdf
- MS Word (.doc and .docx)
- MS Excel (.xls and .xlsx)
- MS Powerpoint (.ppt and .pptx)
- mobi
- epub
- exe
- txt"
The system shall not display the icon as part of the link that appears for the list item title.
The system shall display the icon before the file size
The system shall not display an icon for file types not included in the list of icons in 2.1.5.1
"The system shall display the list item with file type extension and file size for files that have no associated icon.  An example would be: 
File Title (.filetype) (5.3 MB)  "
The system shall not display the file extension and filetype as part of the link that appears for the list item title.
The system shall not display the file extension and filetype if the file is of type HTML
The system shall display the file size for all file content types, rounded to the nearest integer.
The system shall display the file size in bytes if the file size is less than 1 KB.
The system shall display the file size in KB if the file size is less than 1 MB.
The system shall display the file size in MB if the file size is more than1 MB.
The system shall not display the file size if the file type is HTML

## Form Display
