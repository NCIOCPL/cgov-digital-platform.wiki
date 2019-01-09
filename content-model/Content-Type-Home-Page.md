### Items to Discuss/Verify
* Remove: 
  * Date Display
  * Search Filter
* What is Homepage Type (Timely Content)? Is this pre-NVCG legacy?
* Co-location Message - Bryan thinks it's stupid to keep this field. Let's get rid of it.  With being on cloud, we should not need co-lo anymore.
  * Uses same WYSIWYG as body field 
  * Tooltip Text: Message that appears at the top of colo.cancer.gov. Only used for the homepage of Cancer.gov.
  * Co-location text (prepopulated into WYSIWYG): Some websites of the National Cancer Institute are temporarily unavailable. They will become available as soon as possible.

## Naming
* **Display Name:** Home and Landing
* **Machine-readable Name:** cgov_home_landing

## Description
The starting point of the Cancer.gov website. As an introductory page to the website, the homepage (like landing landing pages) utilizes card containers to create a visually engaging page that helps users navigate to content of interest and content that meets their needs.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
  * Does not appear on the homepage, only on landing pages
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)


## Layout Builder Regions

[[/images/diagrams/layout/home_and_landing/home_and_landing.png|Layout Builder Structure]]

* Hero Header/Banner
  * HTML block that displays provided text on top of the homepage hero banner image at desktop and tablet breakpoints
  * Images (desktop and tablet) for the banner
* Layouts:
  * Primary Feature Card Row
    * Field: Title
      * To only be displayed on Mobile
    * All(?) Nodes displaying the feature card display mode
    * Media types?
    * Raw HTML block
  * Secondary Feature Card Row
    * All(?) Nodes displaying the feature card display mode
    * Media types?
    * Raw HTML block 
  * Guide Card Row 
    * Field: Title
      * To only be displayed on Desktop and Tablet only
    * Guide Card Block (header title, list of links, footer link)
    * Raw HTML block 
  * Multimedia Row 
    * Field: Title
      * To only be displayed on Mobile
    * Multimedia Area:
      * Infographic
      * Video
      * Video Carousel
      * Raw HTML Block
    * Feature Card Area:
      * All(?) Nodes displaying the feature card display mode
      * Raw HTML Block
      * Media types?
  * Thumbnail Row
      * All(?) Nodes displaying the feature card display mode
      * Raw HTML Block
      * Media types?
  * News & Events Row
    * List Row
      * Dynamic List (View)
    * Raw HTML Block
  
## Form Display Order
How the fields should display on the form
### As Is (Lindsay to finalize)
* Title
* Language
* Short Title
* Card Title
* Browser Title
* Meta Description
* Feature Card Description
* List Description
* Posted Date
* Reviewed Date
* Updated Date
* Date Display Mode
* Search Engine Restrictions

## Page Display
News & Events Home/Landing Page: https://hzgfzw.axshare.com/#g=1&p=news___events_landing_homepage



