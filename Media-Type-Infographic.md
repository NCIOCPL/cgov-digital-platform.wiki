## Naming
* **Display Name:** Infographic
* **Machine-readable Name:** cgov_infographic

## Description
Media type for visual representations of information and data.

## Fields
### Common Fields
* [Page Title](Common-Fields#page-title)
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

### Common Media Fields
* [Caption](Media-Type-Images#caption)
* [Alt Text](Media-Type-Images#alt-text)
* [Accessible Text Version](Media-Type-Images#accessible-text-version)

### Unique Fields to This Content Type
#### The Actual Infographic*
  * Required 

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

## Form Display Order (Lindsay Still to Determine Order)
* Caption
* Body
* Alt text
* Accessible Text Version
* The Actual Infographic
* Name
* Promotional Image