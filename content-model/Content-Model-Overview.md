## Open Questions
1. On This Page - how do we want this to work across pages from an editing standpoint?
   * Having a body field with repeating section may alleviate some of the issues, however other things to discuss are:
     * Sometimes the first heading on the page is an H3 (H2 font size was "too big"). Example: [all Cancer Causing Substances](https://www.cancer.gov/about-cancer/causes-prevention/risk/substances) **We should not have to accommodate this, if you want an accordion on mobile, it must be an H2**
     * Sometimes OTP shows both H2 and H3 (with H2s collapsing on mobile) Example: https://www.cancer.gov/about-cancer/coping/caregiver-support.  **This needs to be a conversation with Lynn and content owners to remove those H3s (following the pattern of PDQ where we only show H2s in the OTP).  Analysis shows there are only 10 pages with this pattern**
   * 45 pages have on this page code that doesn't collapse into accordion.  These would need to be cleaned up to use our current code to become accordions on mobile, and then eventually be moved into the new version (post go-live).

   * If there is no heading provided for the section (i.e. no H2), no bullet is drawn in OTP. For the mobile accordion, the content will not be swallowed into the accordion.
   * Future requirement: Heading is not required, however if a heading is missing on any section other than the first section, the user cannot save.

2. How do we want to handle the emergency banner/shut-down area? Are we using qualtrics for this?

## Content Types 

* All = all sites ([microsites](Microsites-Layout-(not-www.cancer.gov)) and www.cancer.gov) aka cgov_site profile
* www = ONLY www.cancer.gov


| Content Type    | Type       | Profile   |
| --------------- | ---------- | --------- |
| [Home Page](Content-Type-Home-Page) | Navigational | All |
| [Landing Page](Content-Type-Landing-Page) | Navigational | All |
| [Cancer Type Home Pages](Content-Type-CTHP) | Navigational | www |
| [Blog Landing Page(Series page)](Content-Type-Blog-Series) (**special) | Navigational | All |
| [Article](Content-Type-Article) | Content Type | All |
| [Factsheets](Content-Type-Factsheet) -- this might be OBE | Content Type | All |
| [Blog Posts](Content-Type-Blog-Posts) | Content Type | All |
| [Press Release](Content-Type-Press-Release) | Content Type | www |
| [Institution](Content-Type-Institution) | Content Type | www (?)|
| [Biography](Content-Type-Biography) | Content Type | All |
| [Event](Content-Type-Event) (new!) | Content Type | All |
| [PDQ Cancer Info Summary](Content-Type-PDQ-Cancer-Information-Summary) (also determine what to do with summaries that had the general/treatment split) | Content Type | www |
| [PDQ Drug Info Summary](Content-Type-PDQ-Drug-Info-Summary) | Content Type | www |
| [General](Content-Type-General) (mix of navigational and content pages) | Special Content Type | All |
| [Mini Landing Page](Content-Type-Mini-Landing-Page) (mix of navigational and content pages -- need to consider syndication and what gets shared out if syndicated -- anything that is layout based) | Special Content Type | All |
| [Cancer Research](Content-Type-Cancer-Research-Page) (mix of navigational and content pages) | Special Content Type | www |
| [App Module](Content-Type-App-Module) | Special Content Type | All |
| [Forms](Content-Type-Forms) | Special Content Type | All |
| [Infographic](Media-Type-Infographic) | Multimedia Pages | All |
| [Video](Media-Type-Video) | Multimedia Pages | All |
| [Images](Media-Type-Images) | Supporting Media | All |
| [Video Carousel](Media-Type-Video-Carousel) | Supporting Media | All |
| [Image Carousel](Media-Type-Image-Carousel) | Supporting Media | All |
| [File](Media-Type-File) | Supporting Media | All |
| [Image Banner](Media-Image-Banner) (new?) | Supporting Media | All |
| [Raw HTML Content Blocks](Content-Type-Raw-HTML-Content-Blocks) | Supporting Content Types | All |
| [Content Blocks](Content-Type-Content-Blocks) | Supporting Content Types | All |

## Vocabularies - belongs to All sites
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

## Content Types to be Deprecated
* Translation Image - no longer necessary since we can translate the text fields while using the same graphic
* Utility Image - If an image is used in content, it should either be an image in our system or part of our theme (e.g. sprites)
* Citations - this becomes a field on content types that use citations, and no longer a content type.