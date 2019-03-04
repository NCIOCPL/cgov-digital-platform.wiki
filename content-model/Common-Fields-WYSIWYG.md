## WYSIWYG Fields

### Simple (Used in captions)
* WYSIWYG Features
  * Bold
  * Italicize
* Allowed elements:
  * \<strong>
  * \<em>

### Streamlined (Used for intro text on blog posts, articles)
* WYSIWYG Features
  * Bold
  * Italicize
  * Headings
  * Bulleted list
  * Ordered list
  * Allows links (internal and external)
  * Glossification 
* Allowed elements:
  * ADRIAN TO DEFINE

### Full HTML (Used for body content)
* WYSIWYG Features (Formatting)
  * Bold
  * Italicize
  * Headings
  * Bulleted list
  * Ordered list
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
  * Pull quotes
    * Full-width with author/attribute
    * Full-width without author/attribute
    * Right-aligned with author/attribute
    * Right-aligned without author/attribute
    * Left-aligned with author/attribute
    * Left-aligned without author/attribute
  * Sortable tables
  * Normal tables
  * Glossification
  * Managed list of links (https://github.com/NCIOCPL/cgov-digital-platform/issues/113)
    * List Item Title | Date | Description | Image
    * List Item Title | Date | Description | No Image
    * List Item Title | Date | No Description | Image
    * List Item Title | Date | No Description | No Image
    * List Item Title | Description | Image
    * List Item Title | Description | No Image
    * List Item Title | No Description | No Image
  * Tweet This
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