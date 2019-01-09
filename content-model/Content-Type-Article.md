## Naming
* **Display Name:** Article
* **Machine-readable Name:** cgov_article

## Description
An information-rich content page that supports some structured information, like On This Page, citations, and inline feature cards. This content is likely to be useful to other websites/parties. As such, when you create an Article, the Syndication field is automatically checked (it can be manually unchecked).

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Posted Date](Common-Fields#Content-Dates)
* [Updated Date](Common-Fields#Content-Dates)
* [Reviewed Date](Common-Fields#Content-Dates)
* [Date Display Mode](Common-Fields#Content-Dates)
* [Intro Text](Common-Fields#Intro-Text)
* [Article Image](Common-Fields#Article-Image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Related Resources](Common-Fields#Related-Resources)
* [Recommended Content](Common-Fields#Recommended-Content)
* [Citations](Common-Fields#Citations)
* [Public Use Text](Common-Fields#Public-Use) - Defaults to checked
* [Syndicate](Common-Fields#Syndicate) - Defaults to checked
* [Syndication Keywords](Common-Fields#Syndication-Keywords)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
### Article Body* 
* **Field Name:** field_article_body
* **Label:** Body
* **Type:** Paragraphs
  * **Allowed Types:** Body Section
* Required: No
* Max characters: N/A
* Tooltip Text: *TBD*
* **Cardinality:** Multiple
* **Translatable:** Yes
* Uses paragraphs_asymmetric_translation_widgets for edit widget. (Important in order to allow translatable)
#### Body Section (Paragraph Type)
##### Heading
* **Field Name:** field_body_section_heading
* **Label:** Heading
* **Type:** Text (plain)
* Required: No
* Max characters: 255
* Tooltip Text: *TBD*
* **Cardinality:** 1
* **Translatable:** Yes
##### Content
* **Field Name:** field_body_section_content
* **Label:** Content
* **Type:** Text (Formatted, Long)
* Required: No
* Max characters: N/A
* Tooltip Text: *TBD*
* **Cardinality:** 1
* **Translatable:** Yes
* **Should use basic HTML format, when it becomes selectable**


## Form Display Order
How the fields should display on the form
### Option 1: Long List; Organized by Alike Fields
* Page Title
* Browser Title
* Short Title
* Card Title

* Meta Description
* List Description
* Feature Card Description

* Pretty URL (group with selecting site section?)

* Intro Text
* Body

* Lead Image
* Promotional Image

* Dates (Posted, Updated, Reviewed)

* Related Resources
* Citations

* Public Use Text
* Syndicate
* Syndication Keywords
* Search Engine Restrictions

### As Is
* Language
* Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Intro Text
* Body
* Article Image
* Promotional Image
* Dates (Posted, Updated, Reviewed)
* Date Display Mode
* Search Engine Restrictions

## Page Display
* Date display rules - when more than one date is selected in Date Display Mode - use the most recent of the dates selected.  Display the label of that date, and that date.  If only one is selected, show the label and the date.  If nothing is selected, no date displays.

https://hzgfzw.axshare.com/#g=1&p=article