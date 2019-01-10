## Things to Discuss
* Press Release Type
  * Keep as text field, not required 
* Add related resources (future sprint)
* Add featured card (click bait)(future sprint)
* Subtitle 
* Simple WYSIWYG for headers across the board - at some point in future (post migration) 

## Naming
* **Display Name:** Press Release
* **Machine-readable Name:** cgov_press_release

## Description
Official newsworthy statement issued from the National Cancer Institute.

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
* [Date Display Mode](Common-Fields#Content-Dates) -- see [requirements](#date-display) below
* [Body](Common-Fields#Body)
* [Article Image](Common-Fields#article-image)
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

#### Subtitle
* **Field Name:** field_press_subtitle
* **Label:** Subtitle 
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 255
* **Cardinality:** 1 
* **Translatable:** Yes

## Form Display Order
How the fields should display on the form
* Page Title
* Subtitle
* Browser Title
* Short Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Pretty URL (group with selecting site section?)
* Body
* Article Image
* Promotional Image
* Dates (Posted, Updated, Reviewed)
* Press Release Type
* Related Resources
* Citations
* Public Use Text
* Search Engine Restrictions

### As Is
* Language 
* Title
* Browser Title
* Short Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Body
* Dates (Posted, Updated, Reviews)
* Date Display Mode
* Sort Date
* Press Release Type
* Article Image
* Promotional Image
* Dates (Posted, Updated, Reviewed)
* Press Release Type
* Search Engine Restrictions

## Page Display
Press Release listing page: https://hzgfzw.axshare.com/#g=1&p=press_release_listing_page 

## Deprecated Fields
* Sort Date
* Tag Cloud (Enter tags that are relevant to work with tag cloud)
  * is this still a working thing?  This can be removed.
* Public Archive - do we need to keep this? Is this functionality still working?  If so, we may want to keep it
* Search Filter Tag (Enter terms to define content for dynamic lists)
  * Needed as it is now or will dynamic lists be handled differently in Drupal?
* Syndication - did not include in the common fields list below. Just want to verify
