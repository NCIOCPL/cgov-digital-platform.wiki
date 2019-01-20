## Outstanding questions
   * Do we need a "layout type" dropdown to signify the difference between home and landing pages?  Otherwise, how will we know whether or not to display the H1 on the page.  Right now, on landing pages, we display the H1 on desktop, tablet and mobile, but not on the homepage.  

**We should add requirements to this later - using the paragraphs module buildout as it was decided in PMO on 1/10 to not use layout builder for now. Leave the layout builder section as future requirements**

## Naming
* **Display Name:** Home and Landing
* **Machine-readable Name:** cgov_home_landing

## Description
The starting point of the website. Home and landing pages utilize card containers to create a visually engaging page that helps users navigate to content of interest and content that meets their needs.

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


## Layout Builder Regions (FUTURE REQUIREMENTS)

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
* News & Events Home/Landing Page: https://hzgfzw.axshare.com/#g=1&p=news___events_landing_homepage
* On Tablet and Mobile, "Featured Content" appears as an H3 above the primary feature card zone (within the teal box), but this label does not appear on desktop.


## Deprecated fields
* Remove: 
  * Date Display - we will never display dates on a home or landing page
  * Search Filter - not used
  * Homepage Type - used for pre-nvcg to select a timely content zone layout, which we no longer have.
  * Co-location Message - With being on cloud, we should not need co-lo anymore.