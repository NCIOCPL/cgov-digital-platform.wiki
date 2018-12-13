## Open Questions
1. On This Page - how do we want this to work across pages from an editing standpoint?
   * Having a body field with repeating section may alleviate some of the issues, however other things to discuss are:
     * Sometimes the first heading on the page is an H3 (H2 font size was "too big". Example: [all Cancer Causing Substances](https://www.cancer.gov/about-cancer/causes-prevention/risk/substances)
     * Sometimes OTP shows both H2 and H3 (with H2s collapsing on mobile) Example: https://www.cancer.gov/about-cancer/coping/caregiver-support
2. How do we want to handle the emergency banner/shut-down area? Are we using qualtrics for this?

## Content Types 

* All = all sites (microsites and www.cancer.gov) aka cgov_site profile
* www = ONLY www.cancer.gov


| Content Type    | Type       | Profile   |
| --------------- | ---------- | --------- |
| [Home Page](Content-Type-Home-Page) | Navigational | All |


* Navigational
  * [Home Page](Content-Type-Home-Page)
  * [Landing Page](Content-Type-Landing-Page)
  * [Cancer Type Home Pages](Content-Type-CTHP)
  * [Blog Landing Page(Series page)](Content-Type-Blog-Series) (**special)
* Content Pages 
  * [Article](Content-Type-Article)
  * [Factsheets](Content-Type-Factsheet)
  * [Blog Posts](Content-Type-Blog-Posts) 
  * Press Release
* Special Content Pages
  * [Institution](Content-Type-Institution)
  * [Biography](Content-Type-Biography) (new!)
  * Event (new!)
  * PDQ Cancer Info Summary
  * PDQ Drug Info Summary
* Mixed Use 
  * General (mix of navigational and content pages)
  * [Topic](Content-Type-Topic-Page) (mix of navigational and content pages -- need to consider syndication and what gets shared out if syndicated -- anything that is layout based)
    * Could we do away with topic by rethinking article page layout?  Or keep topic page but rename to "mini landing page"
  * [Cancer Research](Content-Type-Cancer-Research-Page) (mix of navigational and content pages)
  * App Module
  * Forms
* Multimedia Pages
  * Infographic
  * [Video](Media-Type-Video)
* Supporting Media
  * [Images](Media-Type-Images)
  * Video Carousel
  * Image Carousel
  * File
  * Image Banner (new?)
* Supporting Content Types
  * Raw HTML Content Blocks
  * Content Blocks


## Vocabularies 
* [Site Sections](Vocabularies-Site-Sections)
  * Breadcrumbs, Section Nav, Main Nav

## Content Types to be revisited
* Custom link - Does drupal have a concept for overrides?
* External Link
* Secondary URLs --  also discuss redirects and redirect map
* Best Bets -- this should be defined outside of the content model exercise
* CTHP Feature Card
* CTHP Guide Card
* Managed Lists (really this should be deprecated)
* Dynamic Lists
* Linkable Multimedia (should be deprecated, but still in use for some CTHP Statistics cards)
* Citations - consider looking at 2 types of citations -- non PubMed, and Pub Med

## Content Types to be Deprecated
* Translation Image - no longer necessary since we can translate the text fields while using the same graphic
* Utility Image - If an image is used in content, it should either be an image in our system or part of our theme (e.g. sprites)