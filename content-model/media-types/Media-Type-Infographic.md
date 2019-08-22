## Things to Discuss
* Alt text is not needed on an infographic - we are using the alt text from the associated promotional image.
* If there is accessible text on the infographic, we would use this text.  if not, then use the text from the associated promotional image.
* Are "Infographic Name" and "Page Title" the same thing? If so, we should just reuse the page title common field.

## Naming
* **Display Name:** Infographic
* **Machine-readable Name:** cgov_infographic

## Description
Media type for visual representations of information and data. This content type creates a page for the infographic.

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

### Unique Fields to This Content Type
#### Infographic *
* **Field Name:** field_infographic
  * **Label:** Infographic
  * **Type:** Upload
  * **Required:** Yes
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** Yes 
### How This Content Type Works
* Create an infographic, and upload the infographic to the infographic content type.
* If you would like to promote the infographic across the site (featured as an image or for social media):
  * Create an image in the system, upload the full infographic file as the original source/image and create your crops within the system.
  * Associate the image you just created with the promotional image field on the infographic for sharing across the site.
* To display the full infographic on another content page, insert the infographic content type through the WYSIWYG. On the front-end, the infographic will display with the "View Infographic" overlay (see [NCI at a Glance Infographic](https://www.cancer.gov/about-nci/overview)).


### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.
* On the infographic page, the infographic is always scaled to fit into the page, with an option to "enlarge" to see the full scale infographic.

## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD

## Form Display Order
* Language Dropdown
* Site Section
* Pretty URL
* Name/Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Body
* Accessible Text Version
* Infographic
* Promotional Image
* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Related Resources
* Public Use
* Syndicate
* Syndication Keywords
* Search Engine Restrictions

## Page Display
Please note that the infographic wireframe does not include dates, but the fields and date display mode option ARE included in the form fields above. 
https://hzgfzw.axshare.com/#g=1&p=infographic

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
