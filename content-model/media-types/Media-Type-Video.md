## Items to Discuss/ Recommendations
   1. Remove Related Resources from the video page as it's not being used.
   2. Dates – most video pages currently on C.gov do not select a date to display (requested report to confirm for all videos). Do we want to continue to have Posted, Updated, Reviewed dates & date display mode on this content type? - Pending convo with Content Owners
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
* Page Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Pretty URL (group with selecting site section?)
* Body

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

### Deprecated Fields:
* Thumbnail image upload - this is a holdover from a previous video implementation? Since we use gloimage now, this does not do anything.

