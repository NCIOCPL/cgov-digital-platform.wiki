## Things to Discuss
* Remove
  * Intro text

* Press Release Type
  * Want to verify that we need to continue to label PRs. If so, should this use a dropdown (NCI Press Release; NCI News Note; what are the other labels used?)
* Sort Date
  * Optional field. Select the date that the aggregator widget will use to sort content. This date will override the posted date. 
  * Will this still be needed in Drupal? See first two PRs on the [2013 list page](https://www.cancer.gov/news-events/press-releases/2013) display a 2014 date
  * If left blank, use the posted date.
  * Is there a need to assign a weight to the sorting for when 2 press releases have the same date (but one must appear higher than the other one)

## Naming
* **Display Name:** Press Release
* **Machine-readable Name:** cgov_press_release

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
* [Body](Common-Fields#Body)
* [Article Image](Common-Fields#article-image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Citations](Common-Fields#Citations)
* [Public Use Text](Common-Fields#Public-Use) - Default to unchecked
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
#### Press Release Type (see Things to Discuss at top)
* **Field Name:** field_press_release_type
* **Label:** Press Release Type
* **Type:** dropdown or text (plain)
* **Required:** No
* **Cardinality:**
* **Translatable:**

#### Sort Date (see Things to Discuss at top)
* **Field Name:** field_sort_date
* **Label:** Sort Date
* **Type:** Date
* **Required:** No
* **Tooltip Text:** Select the date to be used to sort content. This date will override the posted date (for sorting)
* **Cardinality:** 1
* **Translatable:** Yes

#### Search Filter Tag (see Things to Discuss at top)

## Form Display Order
How the fields should display on the form
* Page Title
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
* Sort Date
* Press Release Type
* Related Resources
* Citations
* Public Use Text
* Search Engine Restrictions


## Page Display
Press Release listing page: https://hzgfzw.axshare.com/#g=1&p=press_release_listing_page 

## Deprecated Fields
* Subheader
  * currently not in use - can we remove?
* Tag Cloud (Enter tags that are relevant to work with tag cloud)
  * is this still a working thing?  This can be removed.
* Public Archive - do we need to keep this? Is this functionality still working?  If so, we may want to keep it
* Search Filter Tag (Enter terms to define content for dynamic lists)
  * Needed as it is now or will dynamic lists be handled differently in Drupal?
* Syndication - did not include in the common fields list below. Just want to verify
