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
* [Page Title](Common-Fields#page-title) --> note: this will actually
* [Short Title](Common-Fields#short-title)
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
* [Syndicate](Common-Fields#Syndicate) - Defaults to unchecked 
* [Syndication Keywords](Common-Fields#Syndication-Keywords)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Common Media Fields
* [Accessible Text Version](Media-Type-Images#accessible-text-version)

### Unique Fields to This Content Type
#### The Actual Infographic* 
* **Field Name:** field_infographic
  * **Label:** Infographic
  * **Type:** Upload
  * **Required:** Yes
  * **Tooltip Text:** 
  * **Cardinality:** 1
  * **Translatable:** Yes 

#### Name*
Infographic name in system 
  * **Field Name:** *This should be the Entity(node, media) Title*
  * **Label:** Name 
  * **Type:** *This should be the Entity(node, media) Title*
  * **Required:** Yes
  * **Max characters:** 255
  * **Tooltip Text:** This is the name of the image, to be displayed in the system.
  * **Cardinality:** 1
  * **Translatable:** Yes 

### How This Content Type Works
* You must first create an image in the system. You will upload the full infographic file as the original source/image and create your crops within the system.
* You will then create an infographic, associating the image you just created with the promotional image field on the infographic.
* To display the full infographic on another content page, insert the infographic content type through the WYSIWYG. On the front-end, the infographic will display with the "View Infographic" overlay (see [NCI at a Glance Infographic](https://www.cancer.gov/about-nci/overview)).

### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.
* On the infographic page, the infographic is always scaled to fit into the page, with an option to "enlarge" to see the full scale infographic.

## Form Display Order
* Name/Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Body
* Pretty URL (group with selecting site section?)
* Accessible Text Version
* The Actual Infographic
* Promotional Image
* Public Use
* Syndicate
* Syndication Keywords
* Search Engine Restrictions