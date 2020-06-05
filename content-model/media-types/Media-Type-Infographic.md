## Things to Discuss
* 

## Naming
* **Display Name:** Infographic
* **Machine-readable Name:** cgov_infographic

## Description
Media type for visual representations of information and data. This content type creates a page for the infographic.

In June 2020, the content type and front end template were updated. Changes include: 

- Add a mobile version
- Pull infographic file for inline placement
- Sttreamline metatda
- Change click behavior from link to page to opening file



## How This Content Type Works

* Create an infographic, and upload the infographic to the infographic content type.
* To display the full infographic on another content page, insert the infographic content type through the WYSIWYG. (see [NCI at a Glance Infographic](https://www.cancer.gov/about-nci/overview)).
* If you would like to promote the infographic across the site (in a card, list, or for social media), the promotional image associated with the ifnographic will display.


### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.
* Both the alt text and the longdesc (if provided) will be visible - on both the infographic page and if the infographic is placed in-line
* On the infographic page, the infographic is always scaled to fit into the page, with an option to "View and Print Infographic" to see the full scale infographic in a new tab.



## Fields

### Common Fields
* [Page Title](Common-Fields#page-title)
* [Card Title](Common-Fields#card-title)
* [Browser Title](Common-Fields#browser-title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Posted Date](Common-Fields#Content-Dates)
* [Updated Date](Common-Fields#Content-Dates)
* [Reviewed Date](Common-Fields#Content-Dates)
* [Date Display Mode](Common-Fields#Content-Dates)
* [Body](Common-Fields#body)
* [Promotional Image](Common-Fields#promotional-image)
* [Public Use Text](Common-Fields#Public-Use) - Defaults to checked
* [Related Resources](Common-Fields#Related-Resources)
* [Syndicate](Common-Fields#Syndicate) - Defaults to unchecked 
* [Syndication Keywords](Common-Fields#Syndication-Keywords)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Common Media Fields
* [Accessible Text Version](Media-Type-Images#accessible-text-version)
* [Alt Text](/Media-Type-Images#alt-text)
* [Caption](/Media-Type-Images#caption)

### Unique Fields to This Content Type
#### Infographic - Desktop
* **Field Name:** field_infographic
  * **Label:** Infographic – Desktop Version
  * **Type:** Upload
  * **Required:** Yes
  * **Tooltip Text:** Desktop version of the infographic. One file only. 256 MB limit. Allowed types: png gif jpg jpeg.
  * **Cardinality:** 1
  * **Translatable:** Yes 
  * **NOTE**Generates Alt Text field 



#### Infographic - Mobile

* **Field Name:** field_infographic_mobile
  * **Label:** Infographic – Mobile Version
  * **Type:** Upload
  * **Required:** No
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** Yes 
  * **NOTE**: this field does not display an alt text field



## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD

## Form Display Order
* Language Dropdown
* Site Section
* Pretty URL
* Name (Title)
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Body
* Caption
* Accessible Text Version
* Infographic - Desktop Version
* Infographic - Mobile Version
* Promotional Image
* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Public Use
* Syndicate
* Syndication Keywords
* Search Engine Restrictions

## Page Display
Invision: https://publicis.invisionapp.com/share/CJW8VVAV87U#/screens



# Example URLs:
## Infographic Pages: 
* With body text: 
  * https://www.cancer.gov/about-nci/overview/nci-at-a-glance
  * https://www.cancer.gov/research/areas/biology/human-tumor-atlas-network-infographic
* Without body text: 
  * https://www.cancer.gov/about-cancer/treatment/clinical-trials/nci-supported/pediatric-match/pediatric-match-infographic
  * https://www.cancer.gov/about-nci/organization/crchd/inp/screen-to-save/connect/screen-to-save-infographic

## Embedded Infographic:
* On a landing page: https://www.cancer.gov/research
* Media Highlight Right Small: https://www.cancer.gov/grants-training/apply-grant
* Media Highlight Right Medium: 
  * https://www.cancer.gov/grants-training/policies-process/overview
  * https://www.cancer.gov/grants-training/training/about
* Media Highlight Center: 
  * https://www.cancer.gov/research/areas/clinical-trials/nctn 
  * https://www.cancer.gov/about-nci/organization/ccg/research/genomic-pipeline