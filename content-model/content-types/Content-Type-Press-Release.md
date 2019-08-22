## Naming
* **Display Name:** Press Release
* **Machine-readable Name:** cgov_press_release

## Description
Official newsworthy statement issued from the National Cancer Institute.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Posted Date](Common-Fields#Content-Dates)
* [Updated Date](Common-Fields#Content-Dates)
* [Reviewed Date](Common-Fields#Content-Dates)
* [Date Display Mode](Common-Fields#Content-Dates) -- see [requirements](#date-display) below
* [Body](Common-Fields#Body)
* [Lead Image](Common-Fields#lead-image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Related Resources](Common-Fields#Related-resources)
* [Recommended Content](Common-Fields#Recommended-Content)
* [Citations](Common-Fields#Citations)
* [Public Use Text](Common-Fields#Public-Use) - Default to unchecked
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type

#### Date Display
* Sort by Posted Date
* Display all dates that are selected
* Display Posted Date

#### Press Release Type 
* **Field Name:** field_press_release_type
* **Label:** Press Release Type
* **Type:** Text (plain)
* **Required:** No
* **Cardinality:** 1 
* **Translatable:** Yes

#### Subtitle - note this field will not display right now, it is here for future use
* **Field Name:** field_press_subtitle
* **Label:** Subtitle 
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 255
* **Cardinality:** 1 
* **Translatable:** Yes

#### Content block for Press Info 
In order to allow content owners to edit a reusable content block on the press release content type, which appears for contact info:
  * We need to add a "press_release_contact" region into which the content block is placed
    * Then, on install:
      * Create a content block for the Press Release contact info
      * Add the block to the press_release_contact
  * Have the template display the press release contact on all press releases

## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD

## Form Display Order 
(updated by Lindsay on 2/4)
How the fields should display on the form
* Language
* Site Section
* Pretty URL 
* Page Title
* Subtitle
* Press Release Type
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Body
* Lead Image
* Promotional Image
* Dates (Posted, Updated, Reviewed)
* Date Display Mode
* Related Resources
* Citations
* Public Use Text
* Search Engine Restrictions

## Page Display
Press Release listing page: https://hzgfzw.axshare.com/#g=1&p=press_release_listing_page 

# Example URLs
* Press Release with Posted Date: https://www.cancer.gov/news-events/press-releases/2019/BRCA-exchange
* Press Release with Posted and Updated Date: https://www.cancer.gov/news-events/press-releases/2013/PanCanPerspective2013
* Press Release with Lead Image: https://www.cancer.gov/news-events/press-releases/2019/BRCA-exchange
* Press Release with Public Use Text: https://www.cancer.gov/news-events/press-releases/2019/BRCA-exchange
* Press Release with Citations: https://www.cancer.gov/news-events/press-releases/2018/annual-report-nation-2018

## Deprecated Fields
* Short Title
* Sort Date
* Tag Cloud
* Search Filter Tag
* Syndication 
* Public Archive - Confirmed with content owners, no longer needed.