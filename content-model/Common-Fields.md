When we define display fallback rules below, ensure that you review the specific display element requirements to determine rules.

## Title Fields

### Page Title* 
Used as the H1 on the page, and used in some lists
* **Field Name:** *This should be the Entity(node, media) Title*
* **Label:** Page Title
* **Type:** *This should be the Entity(node, media) Title*
* **Required:** Yes
* **Max characters:** 255
* **Tooltip Text:** Unique and descriptive Title (H1 heading) for the page. [Displays on: Lists, SEO best practice – 75 characters including spaces]
* **Cardinality:** 1
* **Translatable:** Yes

### Short Title* 
Used in many lists, and on CTHP Research pages. Used for social media promotion. Fallback for other not-required title fields
* **Field Name:** field_short_title
* **Label:** Short Title
* **Type:** Text (plain)
* Required: Yes
* Max characters: 100
* Tooltip Text: Short title for the page. [Displays on: CTHP Research Cards, Social Media Sharing, Compact Lists, and when Browser Title or Card Title is blank. SEO best practice – 45 characters including spaces]
* **Cardinality:** 1
* **Translatable:** Yes

### Card Title
Used in feature and thumbnail cards
* **Field Name:** field_card_title
* **Label:** Card Title
* **Type:** Text (plain)
* Not required
  * If this field is empty, on display, we should show the short title
* Max Characters: 100
* Tooltip Text: Leave blank for feature card team to fill in as needed. [Displays on: Home or Landing page Feature Card. SEO best practice – 45 characters including spaces]
* **Cardinality:** 1
* **Translatable:** Yes

### Browser Title 
Used as a part of the <title>
* **Field Name:** field_browser_title
* **Label:** Browser Title
* **Type:** Text (plain)
* Not required
  * If this field is empty, on display, we should show the short title
* Max Characters: 100
* Tooltip Text: Abbreviated version of page title that will appear on browser tabs and in search engine results. Browser titles are appended with National Cancer Institute automatically. [Displays in: Site-wide and external search results. SEO best practice – 42 characters including spaces and excluding NCI]
* **Cardinality:** 1
* **Translatable:** Yes

## Descriptions
### Meta-Description*
Used for SEO (this would be different from description, since it's for advertising our content within search engines)
* **Field Name:** field_page_description
* **Label:** Meta Description
* **Type:** Text (plain)
* **Required**: Yes
* Max Characters: 320
* Validation Rules:
  * No HTML allowed in this field
* **Cardinality:** 1
* **Translatable:** Yes


### List Description
Used for all manual and dynamic lists (except compact list) , and thumbnail cards
* **Field Name:** field_list_description
* **Label:** List Description
* **Type:** Text (plain)
* **Required**: No
* Max Characters: 320
* Validation Rules:
  * No HTML allowed in this field
  * If this field is empty, on display, we would use meta-description
* **Cardinality:** 1
* **Translatable:** Yes


### Feature Card Description
Used for feature cards, and compact lists
* **Field Name:** field_feature_card_description
* **Label:** Feature Card Description
* **Type:** Text (plain)
* **Required**: No
  * If this field is empty, nothing displays
* Max Characters: 255
* Validation Rules:
  * No HTML allowed in this field
* Tooltip Text: Concise description for the page. [Displays on: Home/Landing page feature cards. SEO best practice – 75 characters including spaces]
* **Cardinality:** 1
* **Translatable:** Yes

## Content Dates
Content dates are the dates which are displayed on the front-end. These differ from system dates, as content owners do not usually set/modify the update date unless there were significant changes to the content. (e.g. information from new publications change treatment options)

### Posted Date*
* **Field Name:** field_date_posted
* **Label:** Posted Date
* **Type:** Date (date only)
* **Widget:** 
* **Required**: Yes
  * Defaults to current date
* Tooltip Text: Date the content was posted. Defaults to today's date but can be overridden. [Display, Date]
* **Cardinality:** 1
* **Translatable:** Yes

### Reviewed Date *
* **Field Name:** field_date_reviewed
* **Label:** Reviewed Date
* **Type:** Date (date only)
* **Widget:** 
* **Required**: Yes
  * Defaults to current date
* Tooltip Text: Date that the content was last reviewed by subject matter expert. Defaults to today's date but can be overridden. 
* **Cardinality:** 1
* **Translatable:** Yes

### Updated Date *
* **Field Name:** field_date_updated
* **Label:** Updated Date
* **Type:** Date (date only)
* **Widget:** 
* **Required**: Yes
  * Defaults to current date
* Tooltip Text: Date that changes were published to body text of page.
* **Cardinality:** 1
* **Translatable:** Yes

### Date display mode - Keep as is with current rules (dependent on content type, see specific content type page for rules)
* **Field Name:** field_date_display_mode
* **Label:** Date Display Mode
* **Type:** List with multiple selections
  * Posted Date
  * Reviewed Date
  * Updated Date
* **Widget:** 
* **Required**: No
* Tooltip Text: Select which date to display. [Displays on page, beneath the body text. On lists, most recent date is displayed.]
* **Cardinality:** 1
* **Translatable:** Yes

## Images
### Lead Image
This is used for the main image on an article content type (top right image), and will be used for promotional information unless the alternate promotional image is provided.  

* **Field Name:** field_image_lead
* **Label:** Lead Image
* **Type:** Entity Reference
  * Allows media:image
* **Required**: No
* Rules: This pulls the "article" crop from the referenced image for display
* Tooltip Text: 
* **Cardinality:** 1
* **Translatable:** Yes

### Promotional Image
This is used for promotional images

* **Field Name:** field_image_promotional
* **Label:** Promotional Image
* **Type:** Entity Reference
  * Allows media:image
* **Required**: No
  ** If provided, and the content type has a lead image, this will override the lead image's crops for the different areas promotional images (feature cards, panoramic, thumbnail as specified) appear.
  ** If not provided, and the content type that has a lead image, the lead image's crops will be used for the different areas promotional images appear. 
* Tooltip Text: 
* **Cardinality:** 1
* **Translatable:** Yes

## Other Common Fields
### Pretty URL 
Used as the "tail" of the URL. When building URL aliases for the page, the parent section's pretty URL path is pre-pended to this. If empty, then the page inherits the parent section's pretty URL path as its alias.
* **Field Name:** pretty_url
* **Label:** Pretty URL
* **Required**: No
* Max Characters: 100
* Validation Rules:
  * No capital letters
  * Only allows 0-9, a-z, and - (dash)
  * When preceded by the parent section's pretty URL path, the full alias must be unique within the site
    * This includes validating against any microsite (future requirement)
* **Cardinality:** 1
* **Translatable:** Yes

### [Site Sections](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Vocabularies-Site-Sections)

### Related Resources
Users should be able to select any(?) nodes, select media types (videos, infographics, documents)
* **Field Name:** field_related_resources
* **Label:** Related Resources
* **Type:** Paragraph
* **Required**: No
* Tooltip Text: 
* Fields within the paragraph:
  * Managed Link
    * Override Title (text field)
    * Override Description (text field - this never displays on the front-end, do we need to have this?)
    * Link Entity
  * External Link
    * Link
    * Link Title
    * Link Description
    * Image
* **Cardinality:** Infinite
* **Translatable:** Yes

### Recommended Content
  * **Field Name:** field_recommended_content
  * **Label:** Recommended Content
  * **Type:** Link
  * **Required:** No
  * **Tooltip Text:** 
  * **Cardinality:** 3 (Only want to display 3, even if more put in)
  * **Translatable:** No

### Search Engine Restrictions*
Used to indicate how this page should be handled by both internal (sitewide search) and external (google) search engines.
* **Field Name:** field_search_engine_restrictions
* **Label:** Search Engine Restrictions
* **Type:** Dropdown
  * Include in search (default checked)
* **Required**: Yes
* Validations:
  * Include in search would be selected by default, with the option to switch to exclude
* Tooltip Text: Used to indicate how a page should be handled by both internal (sitewide search) and external (Google) search engines.
* App Modules should not show up in the sitemap. Its the job of the app module to "deal" with its own sitemap. See [NCISEO-151](https://tracker.nci.nih.gov/browse/NCISEO-151))
* **Cardinality:** 1
* **Translatable:** Yes

### Syndicate
Used to syndicate content out to HHS - is this allowed for all microsites?
* **Field Name:** field_syndicate
* **Label:** Syndicate
* **Type:** Checkbox 
  * Syndicate (default depends on content type, see each content type)
* **Required**: No
* Validations:
* **Cardinality:** 1
* **Translatable:** Yes


### Syndication Keywords
Keywords that are used for HHS Syndication
* **Field Name:** syndication_keywords
* **Label:** Syndication Keywords
* **Required**: No
* **Type:** Text Field
* Validations:
   * This would only be available on content types that are syndicated
* Tooltip Text: Keywords used for HHS Syndication
* **Cardinality:** 1
* *Translatable:* Yes
* Future requirement/possibility of becoming a taxonomy

### Public Use 
Used to display whether the information on the page is considered to be for public use/reuse.  For articles and blog posts, this should be default to checked. 
* **Field Name:** field_public_use
* **Label:** Public Use
* **Type:** Checkbox **(default depends on content type, see each content type)**
   * Public Use
* **Required**: No
* Validations:
  * If this is checked, the Public Reuse text should then appear on the page
* Tooltip Text: 
* **Cardinality:** 1
* **Translatable:** Yes

## Content Fields
### Intro Text
* Uses the [WYSIWYG](Common-Fields-WYSIWYG#Streamlined) as body field (Streamlined WYSIWYG)
* Tooltip Text: Introductory text for the content on the page. [Displays above the body content; no character limit]
* Front-end styling depends on the content type (blogs has a special styling that others do not)
### Body
* Uses the [WYSIWYG](Common-Fields-WYSIWYG#Full) as body field (Full WYSIWYG)

## Citations 
This is used on articles, factsheets, and blogs. Should be able to add multiple citations.

### Citation Content
* **Field Name:** field_citation
* **Label:** Citation
* **Type:** Streamlined WYSIWYG
* **Required**: No
* Tooltip Text: 
* **Cardinality:** Infinite
* **Translatable:** Yes

### Citation Pub Med ID
* **Field Name:** field_citation_pubmed_id
* **Label:** Pub Med ID
* **Type:** text field
* **Required**: No
* Tooltip Text: 
* Validation: Only allows 0-9 (numbers)
* **Cardinality:** Infinite
* **Translatable:** Yes
**This field should auto generate a URL to the Pub Med Abstract https://www.ncbi.nlm.nih.gov/pubmed/<PUBMEDID>**

## Outstanding Questions/Issues

### Content Series Tag - may exist on Cancer.gov, but not used there.  Pending DCEG analysis for usage for now
Needed to create Dynamic Lists.  This should be the legacy search filter used in a different way (cleaned up from what is currently there).  Allows us to sub-group content. It looks like we may not have dynamic lists anymore (other than Blogs or Press releases) -- need to check with Erin on DCEG needs.
