# Background
On Cancer.gov, and the various microsites, we have two common UX patterns for providing navigation within content:
* Cards
* Lists
(Outside of content we have the Main Nav, Mobile Nav and Section Navs)

While we have a number of different types of lists and styles of lists, we try to keep the markup the same. So this page will focus on the various styles of lists with examples.

# Types of Lists

## List Item Types
While there are a number of list styles that are shared among different types of content, there are at least two common content structures (paragraphs) that we reuse across the non-dynamic lists.
* cgov_internal_link - A paragraph type for handling internal links in the system. 
  * Fields:
    * field_internal_link - The node you are linking to.
    * field_override_title - Optional text that will override the node's title/short_title.
    * field_override_list_description - Optional text that will override the node's field_list_description.
    * field_override_image_promotional - Optional image that will override the node Lead or Promotional image.
* cgov_external_link - A paragraph type for handling external links
  * Fields:
    * field_external_link - The URL for this link.
    * field_override_title - Text that will override the node's title/short_title.
    * field_override_list_description - Text that will override the node's field_list_description.
    * field_override_image_promotional - Image that will override the node Lead or Promotional image.

## Home/Landing and Mini Landing Page Lists
There are two types of lists that can be placed on the landing pages.
### Managed Lists
Managed Lists (cgov_list) allow content owner to create editorially curated lists of links. This is stored as a paragraph type. It has the following fields:
* field_list_title - the title of the list. This is optional and if it is not set, nothing should display. If there is content it is rendered as an \<h2\> tag.
* field_list_item_style - A dropdown that lets the user select the styling of the list items. This references on of the view displays for the cgov_internal_link and cgov_external_link paragraph types.
* field_list_items - A collection of cgov_internal_link and cgov_external_link paragraphs representing the list items. 

### Dynamic Lists
Dynamic lists (cgov_dynamic_list) allow a user to use a Drupal view to dynamically select a set of pages in order to generate a list. These views must exist beforehand, but allow some simple tweaks to the view parameters. When the list is rendered, we pull in metadata from the pages that matched the query, and output the information in list item elements. It has the following fields:
* field_list_title - the title of the list. This is optional and if it is not set, nothing should display. If there is content it is rendered as an \<h2\> tag.
* field_source_view - A Views Reference Field that allows you to select:
  * The View to use
  * The view display of that view to render
  * Optional Settings:
    * Show the view title - never select this
    * Number of items to display
    * Display Pager - should a pager be drawn
    * Arguments - parameters to pass to the view. (For example, year for the press release archive)

## Other List Uses
We also have a number of more places where we display list items:
* Related Resources - A collection of cgov_internal_link and cgov_external_link paragraphs. Related Resources are displayed at the bottom of content pages.
* Cancer Research Pages - A collection of cgov_internal_link and cgov_external_link paragraphs. They are a component of cancer type homepages.
* Links within Cancer Type Homepage Guide Cards
  * PDQ Links - Straight up entity reference to PDQ Cancer Information Summaries.
  * View More Information - A collection of cgov_internal_link and cgov_external_link paragraphs. Related Resources are displayed at the bottom of content pages.

# List Styles
This is where the meat of the list story comes into play.

### Title Only
Displays the Page Title linked to the page. 

**Managed List Examples**
* https://www.cancer.gov/policies
* https://www.cancer.gov/types/brain/clinical-trials
*Note: this list style has a bullet (see example links). These should **not** be h3s, but just an anchor.*
**Other Examples:**
  * TODO

### Title and Description
The title should be an h3. See #979 for additional markup changes
   * https://www.cancer.gov/about-cancer/treatment/clinical-trials/nci-supported
      * See Testing and Screening Trials
   * http://www.devbox/test/mini-landing/li-title-desc
### Title, Description and Image 
The title should be an h3. See #979 for additional markup changes
   * **Landing Page**
      * https://www.cancer.gov/research
         * See Video Stories item
      * http://www.devbox/test/mini-landing/li-title-desc-img
   * **Non-landingpage** 
      * https://www.cancer.gov/about-cancer/managing-care