## WYSIWYG Fields

### Simple (Used in captions, Body Section Headings)
* WYSIWYG Features
  * Bold
  * Italicize
* Allowed elements:
  * \<strong>
  * \<em>
  * \<p>

### Streamlined (Used for intro text on blog posts, About Blog field on blog series, articles, and citations)
* WYSIWYG Features
  * Bold
  * Italicize
  * Headings
  * Bulleted list
  * Ordered list
  * Allows links (internal and external)
  * Glossification 
* Allowed elements:
  * `<a href hreflang> <em> <strong> <cite>  <code> <ul type> <li> <dl> <dt> <dd> <h2 id> <h3 id> <h4 id> <h5 id> <h6 id> <p>`

### Full HTML (Used for body content)
* WYSIWYG Features (Formatting)
  * Bold
  * Italicize
  * Headings
  * Bulleted list
  * Ordered list
  * Tables
* Embedded node:
  * Inline feature card
    * Feature card left, with image
    * Feature card left, without image
    * Feature card right, with image
    * Feature card right, without image
* Embedded media:
  * [Video player](Media-Type-Video)
  * Infographic
  * [Images](Media-Type-Images)
  * Audio/podcast (OUT OF SCOPE for migration)
* Embedded things:
  * Call out box -- can we use another wysiwyg (streamlined version) for content authors to put in the content?
  * Sortable tables
  * Normal tables
  * Glossification
  * Raw HTML Block
  * Links:
    * Managed links
    * External links
* Not allowed:
  * Script tags
  * Form tags
  * Style tags (Style elements, not style attributes)

### Raw HTML 
* Allows everything (no WYSIWYG)
* No changes to what the user has entered

### Ideas to Deprecate ?
  * Pull quotes
    * Full-width with author/attribute
    * Full-width without author/attribute
    * Right-aligned with author/attribute
    * Right-aligned without author/attribute
    * Left-aligned with author/attribute
    * Left-aligned without author/attribute
  * Tweet This

### Notes for Translations
  * When a piece of content is translated, the wysiwyg content is automatically pulling in the html from the original language (e.g. the English content will appear in the Spanish translation). 
  * Users will typically just clear out the wysiwyg and add in the Spanish content. 
  * Noting here that we should not expect that any managed links or embedded content would automatically pulled in the spanish version of that link or embedded content (even if it exists).