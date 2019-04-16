## Open Questions
1. How do we want to handle the emergency banner/shut-down area? Are we using qualtrics for this?

## Content Types to be revisited
* Secondary URLs --  also discuss redirects and redirect map
* Linkable Multimedia (should be deprecated, but still in use for some CTHP Statistics cards)

## Entity Types
* All = all sites ([microsites](Microsites-Layout-(not-www.cancer.gov)) and www.cancer.gov) aka cgov_site profile
* www = ONLY www.cancer.gov

### Content Types (Nodes)

|      Bundle     | Type       | Profile   |
| --------------- | ---------- | --------- |
| [Home & Landing Page](Content-Type-Home-&-Landing-Page) | Navigational | All |
| [Cancer Type Home Pages](Content-Type-CTHP) | Navigational | www |
| [Blog Landing Page(Series page)](Content-Type-Blog-Series) (**special) | Navigational | All |
| [Article](Content-Type-Article) | Content Type | All |
| [Factsheets](Content-Type-Factsheet) -- REPLACED BY ARTICLE| Content Type | All |
| [Blog Posts](Content-Type-Blog-Posts) | Content Type | All |
| [Press Release](Content-Type-Press-Release) | Content Type | www |
| [Cancer Center](Content-Type-Cancer-Center) | Content Type | www (?)|
| [Biography](Content-Type-Biography) | Content Type | All |
| [Event](Content-Type-Event) (new!) | Content Type | All |
| [PDQ Cancer Info Summary](Content-Type-PDQ-Cancer-Information-Summary) (we will not be migrating the piloted split on PDQ Summaries - general/treatment split) | Content Type | www |
| [PDQ Drug Info Summary](Content-Type-PDQ-Drug-Info-Summary) | Content Type | www |
| [General](Content-Type-General) (mix of navigational and content pages - moving to Article) | Special Content Type | All |
| [Mini Landing Page](Content-Type-Mini-Landing-Page) | Special Content Type | All |
| [Cancer Research](Content-Type-Cancer-Research-Page) (mix of navigational and content pages) | Special Content Type | www |
| [App Module](Content-Type-App-Module) | Special Content Type | All |
| [Forms](Content-Type-Forms) | Special Content Type | All |
| [Video Carousel](Media-Type-Video-Carousel) | Supporting Media | All |
| [Image Carousel](Media-Type-Image-Carousel) | Supporting Media | All |
| [Image Banner](Media-Image-Banner) (new?) | Supporting Media | All |

## Block (block_content)
|     Bundle      |    Embeddable  |  Profile |
| --------------- | -------------- | -------- |
| [Raw HTML Content Blocks](Content-Type-Raw-HTML-Content-Blocks) | YES | All |
| [Content Blocks](Content-Type-Content-Blocks) | YES | All |

### Media
|       Bundle    | Base Type  | Profile   |
| --------------- | ---------- | --------- |
| [Infographic](Media-Type-Infographic) | Image | All |
| [Video](Media-Type-Video) | Image | All |
| [Image](Media-Type-Images) | Image | All |
| [Contextual Image](Media-Type-Images) | Image | All |
| [File](Media-Type-File) | File | All |

### Paragraphs
|    Bundle       | Uses       | Profile   |
| --------------- | ---------- | --------- |
| [Hero Banner](Paragraph-Type-Hero-Banner)| Home & Landing | All |
| [List](Paragraph-Type-List)| Home & Landing, Mini Landing | All |
| [Internal Link](Paragraph-Type-Internal-Link)| Lists, Related Resources Field, CTHP More Info Field, Cancer Research Pages | All |
| [External Link](Paragraph-Type-External-Link)| Lists, Related Resources Field, CTHP More Info Field, Cancer Research Pages | All |
| [Media Link](Paragraph-Type-Media-Link)| Lists, Related Resources Field, CTHP More Info Field, Cancer Research Pages | All |


### Vocabularies - belongs to All sites
* [Site Sections](Vocabularies-Site-Sections)
  * Breadcrumbs, Section Nav, Main Nav

## [Metadata](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Metadata)

## [Re-directs](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Redirects)

## Content Types to be Deprecated
* Translation Image - no longer necessary since we can translate the text fields while using the same graphic
* Utility Image - If an image is used in content, it should either be an image in our system or part of our theme (e.g. sprites)
* Citations - this becomes a field on content types that use citations, and no longer a content type.
* Best Bets -- to be deprecated and replaced with a way to update a spreadsheet 
* Managed Lists (really this should be deprecated)
* Dynamic Lists - these will be views
* Custom link 
  * We are considering replacing these with a local field - how would migration work?
* External Link
  * We are considering replacing these with a local field - how would migration work?
