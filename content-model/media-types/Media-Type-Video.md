## Items to Discuss/ Recommendations
   3. The following are barely in use (or not in use at all) and may not be migrated - Pending convo with content owners ahead of sprint 7 (2/19):
      * source
      * link to source
      * transcript
      * runtime
      * date display mode


## Naming
* **Display Name:** Video
* **Machine-readable Name:** cgov_video

## Description
While videos are hosted on YouTube, this content type is used to embed a YouTube video on a cancer.gov page. If a video is hosted on YouTube, it must be on cancer.gov.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Card Title](Common-Fields#Card-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Site Sections](Vocabularies-Site-Sections)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Body](Common-Fields#Body)
* [Posted Date](Common-Fields#Content-Dates)
* [Updated Date](Common-Fields#Content-Dates)
* [Reviewed Date](Common-Fields#Content-Dates)
* [Date Display Mode](Common-Fields#Content-Dates)
  * Date display rules - when more than one date is selected in Date Display Mode - use the most recent of the dates selected.  Display the label of that date, and that date.  If only one is selected, show the label and the date.  If nothing is selected, no date displays.
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)
* [Related Resources](Common-Fields#Related-Resources)

See [Media Type Images](Media-Type-Images#Common-Media-Fields)
* [Caption](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Media-Type-Images#caption)
* [Original Source](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Media-Type-Images#original-source)

### Unique Fields to This Content Type

#### YouTube Video ID
  * **Field Name:** field_youtube_video_id
  * **Label:** YouTube Video ID
  * **Type:** Text (plain)
  * Not Required (not currently required but should this be?)
  * Max Characters: 250
  * Tooltip Text: Enter the youtube ID for the video.
  * **Translatable:** Yes

### Video Templates still needed
* Video Right, 50%, No title (gloSnVideo50NoTitleRight)
* Video Right, 50%, Title (gloSnVideo50TitleRight)
* Video centered, 75%, No Title (gloSnVideo75NoTitle)
* Video centered, 75%, Title (gloSnVideo75Title)
* Video centered, 100%, No Title (gloSnVideo100NoTitle)
* Video centered, 100%, Title (gloSnVideo100Title)

### Form Display Order 
How the fields should display on the form
* Language Dropdown
* Site Sections
* Pretty URL
* Page Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description

* YouTube ID
* Body
* Caption
* YouTube Video ID
* Original Source

* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Related Resources
* Search Engine Restrictions

### Deprecated Fields:
* Thumbnail image upload - this is a holdover from a previous video implementation? Since we use gloimage now, this does not do anything.

