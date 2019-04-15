## To Discuss/Verify
These pages currently do not display public use or syndication text. Can we remove the following fields from the content type?
* [Public Use Text](Common-Fields#Public-Use)
* [Syndicate](Common-Fields#Syndicate)
* [Syndication Keywords](Common-Fields#Syndication-Keywords)

## Naming
* **Display Name:** Cancer Research List Page
* **Machine-readable Name:** cgov_cancer_research

## Description
Serves as a listing page for research articles on a specific type of cancer, which may include news stories, blog posts, clinical trials, and descriptions of active studies. The first four articles are automatically pulled onto their parent cancer type homepage.

## Fields
### Common Fields
* [Site Sections](Vocabularies-Site-Sections)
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
* [Body](Common-Fields#Body)
* [Lead Image](Common-Fields#Lead-Image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
#### Selected Research Pages
* Users should be able to select any(?) (article, blog post, press release) nodes, select file media type
* The most recent DATE of the selected item should display in between the item title and description (see https://www.cancer.gov/types/liver/research)
  * **Field Name:** field_selected_research
  * **Label:** Selected Research Pages
  * **Type:** Link (TBD)
  * Required: No 
  * **Cardinality:** Infinite
  * **Translatable:** Yes

## Form Display Order
How the fields should display on the form (note: placement of Site Section and Pretty URL within the form fields is intentional. With these site sections, the Page Title will provide users with better context of where this page lives) 
* Language Dropdown
* Page Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Site Section
* Pretty URL
* Body
* Selected Research Pages
* Lead Image
* Promotional Image
* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Search Engine Restrictions


## Page Display
* Date display rules - when more than one date is selected in Date Display Mode - use the most recent of the dates selected.  Display the label of that date, and that date.  If only one is selected, show the label and the date.  If nothing is selected, no date displays.