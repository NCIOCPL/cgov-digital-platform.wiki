# Content Type Home & Landing Page



# Naming

* **Display Name:** Home and Landing
* **Machine-readable Name:** cgov_home_landing
* **Description:**
  
  > The starting point of the website. Home and landing pages utilize card containers to create a visually engaging page that helps users navigate to content of interest and content that meets their needs.
  >
  >
  > This content type has two templates:
  >
  > - Standard
  > - Special Report 
  >
  > The Special Report template will be used starting with the FY 2022 Annual Plan

# Fields
## Common Fields
* [Page Title](Common-Fields#Page-Title)
  * Does not appear on the homepage, only on landing pages
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

## Local Fields

### Page Style
- **Field Name:** field_page_style
- **Label:** Home and Landing Page Style
- **Type**: Dropdown
  - Standard (Default)
  - Special Report
- **Required:** Yes
- **Max characters:** N/A
- **Tooltip Text:** Select a template for the page
- **Cardinality:** 1
- **Translatable:** No

### Hero Image
#### Image
* Desktop image (1025 breakpoint and above)
* Tablet image (displays once user hits 1024 breakpoint)
* Does not display an image on mobile
#### Text Overlay
* On desktop, overlays the image as white text
* On tablet, displays at the bottom of the image as white text in a dark gray box overlay
#### Hero Image Field Requirements: 
  * **Field Name:** field_hero_banner
  * **Label:** Contents
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * [cgov_hero_banner](Paragraph-Type-Hero-Banner)
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** The Hero Banner for the Landing Page.
  * **Cardinality:** 1
  * **Translatable:** Yes

### Landing Page Contents
  * **Field Name:** field_landing_contents
  * **Label:** Contents
  * **Type:** Paragraphs
    * Using Asymmetrical Translation Widget
    * **Allowed Types:**
      * cgov_primary_feature_row
      * cgov_secondary_feature_row
      * cgov_multimedia_row
      * cgov_thumbnail_row
      * cgov_column_one
      * cgov_column_two
  * **Required:** No
  * **Max characters:** N/A
  * **Tooltip Text:** Contents of the Landing Page.
  * **Cardinality:** Unlimited
  * **Translatable:** Yes

#### Diagram for Landing Page Contents
[[/images/diagrams/layout/home_and_landing/home_and_landing.png|Layout Builder Structure]]


# Paragraph Types

## Contents

### Raw HTML Content Block
* **Display Name:** Raw Html Content
* **Machine-readable Name:** cgov_card_raw_html
* **Description:** Raw HTML to be used as a Card or content in a Column.
* **Fields**
  * **HTML Content**
    * **Field Name:** field_html_content
    * **Label:** HTML Content
    * **Type:** Full HTML Field
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:**
    * **Cardinality:** 1
    * **Translatable:** No

### Internal Promotional Card
This is used for both Primary feature, Secondary feature and thumbnail cards to promote content from within the web site.
* **Display Name:** Promo Card
* **Machine-readable Name:** cgov_card_internal
* **Description:** Feature content in a card display.
* **Fields**
  * **Override Card Title**
    * **Field Name:** field_override_card_title
    * **Label:** Override Card Title
    * **Type:** Text (plain)
    * **Required:** No
    * **Max characters:** 100
    * **Tooltip Text:** Used to override the page's card title. Leave blank if no need to override.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Override Card Description**
    * **Field Name:** field_override_card_description
    * **Label:** Override Card Description
    * **Type:**  Text (plain)
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** Used to override the page's card description. Leave blank if no need to override.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Featured Item**
    * **Field Name:** field_featured_item
    * **Label:** Featured Item
    * **Type:**  Entity Reference
      * Use Content Browser
      * **Allowed Types:**
        * Nodes - If we limit the types, then we will have issues with sub-profiles needing to control what is allowed. So we should NOT limit the Node type - then it will allow whatever types exist in the profile.
    * **Required:** Yes
    * **Max characters:** N/A
    * **Tooltip Text:**
    * **Cardinality:** 1
    * **Translatable:** No

### External Promotional Card
This is used for both Primary and Secondary feature cards to promote content outside of the web site.
NOTE: This uses the same override fields as above to hopefully simplify templates used for the cards.
* **Display Name:** External Promo Card
* **Machine-readable Name:** cgov_card_external
* **Description:** Featured external content in a card display.
* **Fields**
  * **Card Title**
    * **Field Name:** field_override_card_title
    * **Label:** Card Title
    * **Type:** Text (plain)
    * **Required:** No
    * **Max characters:** 100
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No
  * **Card Description**
    * **Field Name:** field_override_card_description
    * **Label:** Card Description
    * **Type:**  Text (plain)
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No
  * **Promotional Image**
    * **Field Name:** field_image_promotional
    * **Label:** Promotional Image
    * **Type:** Entity Reference
      * **Allowed Content**
        * cgov_image
    * **Required:** Yes
    * **Max characters:** 
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No
  * **Featured Item Url**
    * **Field Name:** field_featured_url
    * **Label:** Featured Item Url
    * **Type:**  Text (plain)?? or Link?
    * **Required:** Yes
    * **Max characters:** N/A
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No

### Multimedia Card
This is used for the multimedia card.
* **Display Name:** Multimedia Card
* **Machine-readable Name:** cgov_card_multimedia
* **Description:** Multimedia card with player.
* **Fields**
  * **Override Card Title**
    * **Field Name:** field_override_card_title
    * **Label:** Override Card Title
    * **Type:** Text (plain)
    * **Required:** No
    * **Max characters:** 100
    * **Tooltip Text:** Used to override the page's card title. Leave blank if no need to override.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Override Card Description**
    * **Field Name:** field_override_card_description
    * **Label:** Override Card Description
    * **Type:**  Text (plain)
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** Used to override the page's card description. Leave blank if no need to override.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Featured Media**
    * **Field Name:** field_featured_media
    * **Label:** Featured Media
    * **Type:**  Entity Reference
      * Use Content Browser
      * **Allowed Types:**
        * Media - This should only be the core media types that have pages.
    * **Required:** Yes
    * **Max characters:** N/A
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No

### View Block
* **Display Name:** View Display
* **Machine-readable Name:** cgov_card_view
* **Description:** Dynamic listing of content to be used as a Card or content in a Column.
* **Fields**
  * **View Content**
    * **Field Name:** field_view
    * **Label:** View Content
    * **Type:** Views Reference
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:**
    * **Cardinality:** 1
    * **Translatable:** No


## Containers - Standard Template

### Primary Feature Card Row
* **Display Name:** Primary Feature Card Row
* **Machine-readable Name:** cgov_primary_feature_row
* **Description:** Container for Feature Cards displayed in the primary display style.
* **Fields**
  * **Title**
    * **Field Name:** field_title
    * **Label:** Title
    * **Type:** Text Field
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** The text appearing at the top of the display on mobile.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Cards**
    * **Field Name:** field_row_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** 3
    * **Translatable:** No

### Secondary Feature Card Row
* **Display Name:** Secondary Feature Card Row
* **Machine-readable Name:** cgov_secondary_feature_row
* **Description:** Container for Feature Cards displayed in the secondary display style.
* **Fields**
  * **Cards**
    * **Field Name:** field_row_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** 3
    * **Translatable:** No

### Guide Card Row
* **Display Name:** Guide Card Row
* **Machine-readable Name:** cgov_guide_row
* **Description:** Container for Guide Cards.
* **Fields**
  * **Title**
    * **Field Name:** field_title
    * **Label:** Title
    * **Type:** Text Field
    * **Required:** No
    * **Max characters:** 255
    * **Tooltip Text:** The text appearing at the top of the display on mobile.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Cards**
    * **Field Name:** field_guide_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** 3
    * **Translatable:** No

### Multimedia Row
* **Display Name:** Multimedia Row
* **Machine-readable Name:** cgov_multimedia_row
* **Description:** Multimedia row with media player and featured item.
* **Fields**
  * **Multimedia Item**
    * **Field Name:** field_mm_cards
    * **Label:** Multimedia Item
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_multimedia
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The multimedia item of the Multimedia row.
    * **Cardinality:** 1
    * **Translatable:** No
  * **Featured Item**
    * **Field Name:** field_one_card
    * **Label:** Featured Item
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The featured item of the Multimedia row.
    * **Cardinality:** 1
    * **Translatable:** No

### Thumbnail Card Row
* **Display Name:** Thumbnail Card Row
* **Machine-readable Name:** cgov_thumbnail_row
* **Description:** Container for thumbnail cards.
* **Fields**
  * **Cards**
    * **Field Name:** field_row_cards
    * **Label:** Cards
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_internal
        * cgov_card_external
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The cards for this card container.
    * **Cardinality:** Unlimited
    * **Translatable:** No

### One Column Container
This is for use by the Cancer Types Landing Page and the Spanish Grants and Training.
* **Display Name:** One Column Container
* **Machine-readable Name:** cgov_column_one
* **Description:** Container for content blocks and views.
* **Fields**
  * **Main Contents**
    * **Field Name:** field_main_contents
    * **Label:** Main Contents
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_view
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The main contents of this container.
    * **Cardinality:** Unlimited
    * **Translatable:** No

### Two Column Container
This is for use by the bottom part of the News & Events Landing Page.
* **Display Name:** Two Column Container
* **Machine-readable Name:** cgov_column_two
* **Description:** Container for two columns of content blocks and views.
* **Fields**
  * **Main Contents**
    * **Field Name:** field_main_contents
    * **Label:** Main Contents
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_view
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The main contents of this container.
    * **Cardinality:** Unlimited
    * **Translatable:** No
  * **Secondary Contents**
    * **Field Name:** field_secondary_contents
    * **Label:** Secondary Contents
    * **Type:** Paragraphs
      * Using Asymmetrical Translation Widget
      * **Allowed Types:**
        * cgov_card_view
        * cgov_card_raw_html
    * **Required:** No
    * **Max characters:** N/A
    * **Tooltip Text:** The secondary contents of this container.
    * **Cardinality:** Unlimited
    * **Translatable:** No



## Containters - Special Report

### Borderless Full-Width Card 

Used only on the Special Report template of a Home and Landing page, and used to promote primary content. Only internal content allowed.

* **Display Name:** Borderless Full-Width Card
* **Machine-readable Name:** cgov_card_borderless
* **Description:** Full width feature card with a button.
* **Fields**
  * **Featured Item**

    * **Field Name:** field_featured_item
    * **Label:** Featured Item
    * **Type:**  Entity Reference
      * Use Content Browser
      * **Allowed Types:**
        * Nodes - If we limit the types, then we will have issues with sub-profiles needing to control what is allowed. So we should NOT limit the Node type - then it will allow whatever types exist in the profile.
    * **Required:** Yes
    * **Max characters:** N/A
    * **Tooltip Text:**
    * **Cardinality:** 1
    * **Translatable:** No

  * **Override Card Title**

    * **Field Name:** field_override_card_title
    * **Label:** Override Card Title
    * **Type:** Text (plain)
    * **Required:** No
    * **Max characters:** 100
    * **Tooltip Text:** Used to override the page's card title. Leave blank if no need to override.
    * **Cardinality:** 1
    * **Translatable:** No

  * **Longer Override Card Description**
    - **Field Name:** field_override_card_longer_description
    - **Label:** Longer Override Card Description
    - **Type:** Text (plain)
    - **Required:** No
    - **Max characters:** 500
    - **Tooltip Text:** Used to override the page’s card description. Leave blank if no need to override.
    - **Cardinality:** 1
    - **Translatable:** No

  * **Override Promotional Image**

    * **Field Name:** field_override_image_promotional
    * **Label:** Promotional Image
    * **Type:** Entity Reference
      * Image browser
      * Display mode: 1:1 crop
      * **Allowed Content**
        * cgov_image
    * **Required:** No
    * **Max characters:** 
    * **Tooltip Text:** 
    * **Cardinality:** 1
    * **Translatable:** No

  * **Button Text**

    * **Field Name:** field_button_text
    * **Label:** Button Text
    * **Type:**  Text (plain)
    * **Required:** Yes
    * **Max characters:** 50
    * **Tooltip Text:** Text of the button pointing to the featured content.
    * **Cardinality:** 1
    * **Translatable:** No

  * **Button Alt Text**
    * **Field Name:** field_button_alt
    * **Label:** Button Alt Text
    * **Type:**  Text (plain)
    * **Required:** No
    * **Max characters:** 125
    * **Tooltip Text:** A description of the link destination for use by screen readers. Suggest using the title of the destination page.
    * **Cardinality:** 1
    * **Translatable:** No
    * Should output "" when no alt text is not entered





### Title-First Feature Card Row 

- **Display Name:** Title-First Feature Card Row
- **Machine-readable Name:** cgov_titlefirst_row
- **Description:** row with left two column card and right one column card
- **Fields**
  - **Two Column Feature Card**
    - **Field Name:** field_twocolumn_card [NEW NAME _ REVIEW]
    - **Label:** Featured Item
    - **Type**:  Paragraphs
      - Using Asymmetrical Translation Widget
      - Allowed Types:
        - cgov_card_internal
        - cgov_card_external
    - **Required:** No
    - **Max characters:** N/A
    - **Tooltip Text:** Appears aligned left on desktop
    - **Cardinality:** 1
    - **Translatable:** No
  - **One Column Feature Card**
    - **Field Name:** field_onecolumn_card [NEW NAME _ REVIEW]
    - **Label:** Featured Item
    - **Type**:  Paragraphs
      - Using Asymmetrical Translation Widget
      - Allowed Types:
        - cgov_card_internal
        - cgov_card_external
    - **Required:** No
    - **Max characters:** N/A
    - **Tooltip Text:** Appears aligned right on desktop
    - **Cardinality:** 1
    - **Translatable:** No



### Alternating Image List

Container for list items

- **Display Name:** Alternating Image List
- **Machine-readable Name:** cgov_altlist_row
- **Description:** Container for list items where the images switch sides 
- Fields
  - Cards
    - **Field Name:** field_list_items
    - **Label:** Links
    - **Type**: Paragraphs
      - **Allowed Types**:
        - field_internal_link
        - field_external_link
    - **Required:** No
    - **Max characters:** N/A
    - **Tooltip Text:** The list items for this list
    - **Cardinality:** Unlimited
    - **Translatable:** No
      

# Page Display

* News & Events Home/Landing Page: https://hzgfzw.axshare.com/#g=1&p=news___events_landing_homepage
* On Tablet and Mobile, "Featured Content" appears as an H3 above the primary feature card zone (within the teal box), but this label does not appear on desktop.



# Deprecated fields

* Remove: 
  * Date Display - we will never display dates on a home or landing page
  * Search Filter - not used
  * Homepage Type - used for pre-nvcg to select a timely content zone layout, which we no longer have.
  * Co-location Message - With being on cloud, we should not need co-lo anymore.

  # Layout Builder Regions (FUTURE REQUIREMENTS)
Layout builder will not be used as the large number of pending issues.

* Hero Header/Banner
  * HTML block that displays provided text on top of the homepage hero banner image at desktop and tablet breakpoints
  * Images (desktop and tablet) for the banner
* Layouts:
  * Primary Feature Card Row
    * Field: Title
      * To only be displayed on Mobile
    * All(?) Nodes displaying the feature card display mode
    * Media types?
    * Raw HTML block
  * Secondary Feature Card Row
    * All(?) Nodes displaying the feature card display mode
    * Media types?
    * Raw HTML block 
  * Guide Card Row 
    * Field: Title
      * To only be displayed on Desktop and Tablet only
    * Guide Card Block (header title, list of links, footer link)
    * Raw HTML block 
  * Multimedia Row 
    * Field: Title
      * To only be displayed on Mobile
    * Multimedia Area:
      * Infographic
      * Video
      * Video Carousel
      * Raw HTML Block
    * Feature Card Area:
      * All(?) Nodes displaying the feature card display mode
      * Raw HTML Block
      * Media types?
  * Thumbnail Row
      * All(?) Nodes displaying the feature card display mode
      * Raw HTML Block
      * Media types?
  * News & Events Row
    * List Row
      * Dynamic List (View)
    * Raw HTML Block

## Meta Data
### Common Metadata

| Metadata Element | Field Mapping                                                |
| ---------------- | ------------------------------------------------------------ |
| Title            | Browser Title                                                |
| twitter:card     | Summary                                                      |
| Description      | Meta-description                                             |
| og:type          | Website                                                      |
| og:url           | URL of page (includes pretty URL)                            |
| og:title         | Browser Title                                                |
| og:desc          | Meta-description                                             |
| og:image         | Map to Promotional Image - If no promotional Image has been provided, the system will add og:image tag to Lead Image |
| og:sitename      | Cancer.gov (en): National Cancer Institute, Cancer.gov (es):Instituto Nacional del Cáncer, DCEG: Division of Cancer Epidemiology & Genetics - National Cancer Institute |

### Local Metadata
dcterms.type | cgvHomeLanding

## Form Field Display
* Language
* Site Section
* Pretty URL
* Page title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Promotional Image
* Contents
* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Search Engine Restrictions

# Example URLs:
* Landing Page with Raw HTML: https://www.cancer.gov/types
* Landing Page with Raw HTML in Primary Card Row, Secondary Feature Cards, Guide Cards and Thumbnail Cards: https://www.cancer.gov/grants-training
* Landing page with Content and Multimedia row: https://www.cancer.gov/espanol/subvenciones-capacitacion