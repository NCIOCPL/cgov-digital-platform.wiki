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

### Managed Lists
We have many places where we list a series of "managed" links. These links are added by a content owner selecting a page on the site to add to the list. When the list is drawn, we pull in metadata from that page that was selected, and output the information in a list item element.

### Dynamic Lists
Dynamic lists are places where we have created a query to dynamically select a set of pages in order to generate a list. When the list is drawn, we pull in metadata from the pages that matched the query, and output the information in list item elements.

## Other List Uses
We also have a number of more places where we display list items:
* Related Resources
* Cancer Research Pages
* Links within Cancer Type Homepage Guide Cards

# List Styles
This is where the meat of the list story comes into play.
