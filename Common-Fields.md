When we define display fallback rules below, ensure that you review the specific display element requirements to determine rules.

## Title Fields

### Page Title* 
Used as the H1 on the page, and used in some lists
* Required field
* Max characters: 255 

### Short Title* 
Used in many lists, and on CTHP Research pages. Used for social media promotion. Fallback for other not-required title fields
* Required field
* Max characters: 100

### Card Title
Used in feature and thumbnail cards
* Not required
  * If this field is empty, on display, we should show the short title
* Max Characters: 100

### Browser Title 
Used as a part of the <title>
* Not required
  * If this field is empty, on display, we should show the short title
* Max Characters: 100

## Descriptions
### Description*
Used for all manual and dynamic lists (except compact list) , thumbnail cards, and meta-description
* Required
* Max Characters: 320
* Validation Rules:
  * No HTML allowed in this field

### Feature Card Description
Used for feature cards, and compact lists
* Not required
  * If this field is empty, nothing displays
* Max Characters: 255
* Validation Rules:
  * No HTML allowed in this field

## Other Fields
### Pretty URL 
Used as the "tail" of the URL. When building URL aliases for the page, the parent section's pretty URL path is pre-pended to this. If empty, then the page inherits the parent section's pretty URL path as its alias.
* Not required
* Max Characters: 100
* Validation Rules:
  * No capital letters
  * Only allows 0-9, a-z, and - (dash)
  * When preceded by the parent section's pretty URL path, the full alias must be unique within the site
    * This includes validating against any microsite (future requirement)

### Search Engine Restrictions
Used to indicate how this page should be handled by both internal (sitewide search) and external (google) search engines.
* Required
* 3 choices:
  * No restrictions
  * Exclude from sitemap and search
  * Exclude from sitemap, include in search
* Default to "No Restrictions"

### Syndication
Used to syndicate content out to HHS 
* 2 choices (default depends - see the content type requirements for more information):
  * Syndicate 
  * Don't Syndicate

## Outstanding Questions/Issues
### Keywords
Used for HHS syndication, currently under review if this should be a Syndication specific field.  
* Open Questions 
  * Can we control what field gets sent to HHS for Syndication? 
  * Should there be actually meta-keywords on our pages, or should we remove it altogether because its not used for Search Engines?  
  * Should there be a difference between the 2 fields (a syndication key words field, and a meta keywords field)
### Public Use
Currently defaulted to checked on Article pages, but not on other pages
* Open Question
  * Should all Articles just have this as part of their template, and not use a checkbox
  * Content items that *could* have it would then get this field (like topic pages, blog pages, etc.)