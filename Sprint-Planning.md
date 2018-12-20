## Sprint 4: 1/2 - 1/18

**Navigation Structure**
* Ability to Create Hierarchical Site Structure
* Ability to Create Pretty URL for "Node" Type

**Sitewide Search**
* Autosuggest
* Sitewide Search API Integration
* Best Bets API 

**Content Types**
* Cancer Types with A-Z List
* Spanish Grants page
* Landing Page Components (feature cards, guide cards, image banner)
* Article

**Press Release**
* Press Release
* Press Release Content Type
* Press Release Listings Page (and listing by year)_
* Press Release RSS Feed
* Listing Block for landing pages
* Contact Us Block

**WYSIWYG Functionality - Embedded Node**
* Inline Feature Card

**Common Display Elements**
* Banner
* Utility Bar
* Back to Top
* Footer
* Page Options (Print, Email, Facebook, Twitter, Pinterest, Font Resizer)

**Other Display Elements**
* On This Page (Automated)

**SEO & Metadata**
* Open Graph Tags
* SEO Metadata
* href lang (metadata toggle between English & Spanish)
* NCI Search Metadata
* Canonical URL
* DTM Analytics Metadata

**PDQ Cancer Info Summary (Bob, Blair)**
* Define data structure of PDQ summary (Bob, Blair) – create ticket in this sprint [#164](https://github.com/NCIOCPL/cgov-digital-platform/issues/164)
* Build data structure [#165](https://github.com/NCIOCPL/cgov-digital-platform/issues/165)
* Define & Implement PDQ workflow [#166](https://github.com/NCIOCPL/cgov-digital-platform/issues/166)
* Build RESTFUL APIs (sprint 5) [#167](https://github.com/NCIOCPL/cgov-digital-platform/issues/167)
  * Come up with approach

**Site structure (Adrian, Brian)**
* Create site section vocabulary [#173](https://github.com/NCIOCPL/cgov-digital-platform/issues/173)
  * Has multiple fields – see wiki
* Create a common field for Pretty URL name [#174](https://github.com/NCIOCPL/cgov-digital-platform/issues/174)
* Write code for validation (for pretty URL on content types themselves, as well as for site sections) [#175](https://github.com/NCIOCPL/cgov-digital-platform/issues/175)
* Create a common field for Site Section [#176](https://github.com/NCIOCPL/cgov-digital-platform/issues/176)
  * Use Janky Drupal dropdown list 
     * FUTURE TICKET: implement a better selector [#209](https://github.com/NCIOCPL/cgov-digital-platform/issues/209)
* Attach common fields to content types (article, home & landing page) [#210](https://github.com/NCIOCPL/cgov-digital-platform/issues/210) & [#211](https://github.com/NCIOCPL/cgov-digital-platform/issues/211)
* Attach pretty url common field with the validator [#182](https://github.com/NCIOCPL/cgov-digital-platform/issues/182) & [#180](https://github.com/NCIOCPL/cgov-digital-platform/issues/180)
* Attach site section common field [#183](https://github.com/NCIOCPL/cgov-digital-platform/issues/183) & [#181](https://github.com/NCIOCPL/cgov-digital-platform/issues/181)
* Path auto (url generation, pretty url) [#184](https://github.com/NCIOCPL/cgov-digital-platform/issues/184)

**Output page metadata**
* SEO metadata (title, desc, etc.) – see common fields [#185](https://github.com/NCIOCPL/cgov-digital-platform/issues/185)
* Opengraph? [#197](https://github.com/NCIOCPL/cgov-digital-platform/issues/197)
* Internal NCI Search (content type, DTM analytics fields) [#196](https://github.com/NCIOCPL/cgov-digital-platform/issues/196)
* Href lang (maybe) [#195](https://github.com/NCIOCPL/cgov-digital-platform/issues/195)

**Common Image fields for content types**
* Promo Image [#169](https://github.com/NCIOCPL/cgov-digital-platform/issues/169)
* Article Image [#170](https://github.com/NCIOCPL/cgov-digital-platform/issues/170)

**Build out APIs (Sarina)**
* Site Wide Search + autosuggest (needs polishing) - dev, qa and potentially staging [#212](https://github.com/NCIOCPL/cgov-digital-platform/issues/212)
* Best Bets (needs polishing) - dev, qa and potentially staging [#213](https://github.com/NCIOCPL/cgov-digital-platform/issues/213)
* Dictionary API for Cancer Terms and Genetics Terms + autosuggest (needs to be created) [#214](https://github.com/NCIOCPL/cgov-digital-platform/issues/214)

Home/Landing Page rev 2 [#168](https://github.com/NCIOCPL/cgov-digital-platform/issues/168)

Press Releases [#155](https://github.com/NCIOCPL/cgov-digital-platform/issues/155)
 

## Sprint 5: 1/21 - 2/1
**Navigation Structure**
* Mega Menu
* Section Navigation
* Desktop/Tablet Menu/Navigation
* Mobile Menu/Navigation
* Breadcrumbs on Desktop and Tablet

**Application Modules - Sitewide Search**
* Results Page
* Best Bets Display
* Definition Match

**Content Types**
* Mini Landing Page (Topic Page content type will migrate into this)

**Blogs**
* Blogs
* Blog Definition
* Blog Post Content Type [#154](https://github.com/NCIOCPL/cgov-digital-platform/issues/154) 
* Feature Cards (Clickbait)
* Blog Navigation (Prev/Next)
* Topic Taxonomy
* Blog Landing Page (Blog Series)[#153](https://github.com/NCIOCPL/cgov-digital-platform/issues/153)
* Featured Posts
* Blog Archive 
* Blog Category
* Blog RSS Feeds
* Blog Commenting (Disqus)

**Supporting Content**
* Image Content Type

**Common Display Elements**
* Main Nav/Megamenu
* Notification Area
* Global Search Bar
* Mobile Site Navigation
* Section Navigation
* Mobile Section Navigation

**SEO & Metadata**
* Favicon

**Microsite Buildout**
* Demo Microsite [#217](https://github.com/NCIOCPL/cgov-digital-platform/issues/217) 
* Demo Cancer.gov site

**Security and Access**
* NIH Login Authentication
* NIH Federated Login
* Single Sign On (SSO)
* Drupal-managed Roles and Permissions

**Migration Framework**
* Migration Framework
* Migration Scripts
* Content Mapping

**Originally on Wiki - not in scope Doc**
**Front end display of all types of navigation**

**Build out APIs + loader:**
**Drug Dictionary + autosuggest [#215](https://github.com/NCIOCPL/cgov-digital-platform/issues/215)**
**Genetics Professional Search [#216](https://github.com/NCIOCPL/cgov-digital-platform/issues/216)**

## Sprint 6: 2/4 - 2/15
**Content Types**
* Landing Page - News & Events Layout
* Institution
* General (mix of navigational and content pages)

**Cancer Type Home Pages**
* Cancer type homepages [#152](https://github.com/NCIOCPL/cgov-digital-platform/issues/152)
* Guide Cards
* Feature Cards (Clickbait)
* Research Cards
* Overview "Card"
* Cancer Research Page

**PDQ**
* Patient and Health Professional Summary Presentation
* Spanish Summaries
* CDR Integration

**Supporting Content**
* PubMed Citations
* Non-PubMed Citations

**Common Display Elements**
* Microsite Name "Area"(not www)
* Linkback Bar(not www)

**Other Display Elements**
* Proactive Chat Modal
* Homepage and Social Media Delighter
* High Charts
* Exit Disclaimer (External Links)
* Reference Tool Tips

## Sprint 7: 2/18 - 3/1
**Content Type**
* Biography
* Event
* Infographic
* Video

**PDQ**
* Drug Info Summaries

**Redirects**
* 301 Redirects
* 302 Redirects
* Promo URLs
* Redirect Map

**Caching**
* Caching
* Server-Level Caching
* CDN Caching (Akamai)
* Browser Caching
* Application-Level Caching
* Test Caching (clearing cache, performance, etc.)

## Sprint 8: 3/4 - 3/15
**Supporting Content**
* Video Carousel [#221](https://github.com/NCIOCPL/cgov-digital-platform/issues/221)
* File [#233](https://github.com/NCIOCPL/cgov-digital-platform/issues/233)

**WYSIWYG Functionality - Embedded Media** 
* Video Player
* Infographic
* Images

**WYSIWYG Functionality - Links**
* Managed links
* External Links

Microsite Buildout - DCEG

## Sprint 9: 3/18 - 3/29
**Forms**
* Form Content Type [#218](https://github.com/NCIOCPL/cgov-digital-platform/issues/218)
* Contact Us [#236](https://github.com/NCIOCPL/cgov-digital-platform/issues/236)
* Contact Us En Espanol [#237](https://github.com/NCIOCPL/cgov-digital-platform/issues/237)
* Genetics Professional Application [#238](https://github.com/NCIOCPL/cgov-digital-platform/issues/238)

**SEO & Metadata**
* XML Sitemap Generation
* Robots.txt

**Microsite Buildout**
* Cancer.gov

**CDR**
* Publish Preview

## Sprint 10: 4/1 - 4/12

Go-Live is 5/1.