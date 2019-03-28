## Open Questions
* This should never happen (because governance) but if the lead image and the promotional image are different, which one will be pulled as the thumbnail on the blog series? 
* Do we need to keep the Cgov Body slot? 
* See questions on https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Type-Article regarding Intro Text

## Naming
* **Display Name:** Blog Post
* **Machine-readable Name:** cgov_blog_post

## Description
An entry posted to a specific blog series. Typically, blogs are updated regularly with new posts authored by an individual or small group.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* Site Sections (Note, this should be inherited from series - this should not be a field on blog posts)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Posted Date](Common-Fields#Content-Dates)
* [Intro Text](Common-Fields#Intro-Text)
* [Body Text](Common-Fields#Body)
* [Lead Image](Common-Fields#Lead-Image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Public Use Text](Common-Fields#Public-Use) - Defaults to Checked
* [Syndicate](Common-Fields#Syndicate) - Defaults to Unchecked
* [Syndication Keywords](Common-Fields#Syndication-Keywords)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)
* [Citations](Common-Fields#Citations)
* [Related Resources](Common-Fields#Related-Resources)
* [Recommended Content](Common-Fields#Recommended-Content)

### Unique Fields for This Content Type
#### Blog Series
  * **Field Name:** field_blog_series
  * **Label:** Blog Series
  * **Type:** 
  * **Required:**
  * **Max characters:**
  * **Tooltip Text:** Select the Blog to which this Post will belong.
  * **Cardinality:** 1
  * **Translatable:** Yes
#### Author
  * **Field Name:** field_author
  * **Label:** Author
  * **Type:** Text Field
  * **Required:**
  * **Max characters:**
  * **Tooltip Text:** Enter the full name of the post's author or enter the applicable NCI staff group, e.g. CRCHD Staff
  * **Cardinality:** 1
  * **Translatable:** Yes
#### Blog Topics
Used to assign (tag) a blog post to an already created category for that blog
  * **Field Name:** field_blog_topics
  * **Label:** Blog Topics
  * **Type:** 
  * **Required:**
  * **Max characters:**
  * **Tooltip Text:** Select terms used to categorize blog posts
  * **Cardinality:** 
  * **Translatable:** 

# Example URLs:
* Blog Post with Posted Date (all blog posts should have posted date): https://www.cancer.gov/news-events/cancer-currents-blog/2018/hpv-vaccine-presidents-cancer-panel-improving-uptake
* Blog Post with Lead Image: https://www.cancer.gov/news-events/cancer-currents-blog/2019/translation-inhibitor-immune-checkpoint-protein
* Article with Public Use Text (any blog post should display this): https://www.cancer.gov/news-events/cancer-currents-blog/2018/hpv-vaccine-presidents-cancer-panel-improving-uptake
* Blog Post with Intro Text: https://www.cancer.gov/news-events/cancer-currents-blog/2018/hpv-vaccine-presidents-cancer-panel-improving-uptake
* Blog Post with Citations: https://www.cancer.gov/research/key-initiatives/ras/ras-central/blog/2018/baccarini-rok
* Blog Post with Related Resources: https://www.cancer.gov/news-events/cancer-currents-blog/2016/targeting-gist-resistance
* Blog Post with Recommended Content: https://www.cancer.gov/news-events/cancer-currents-blog/2019/translation-inhibitor-immune-checkpoint-protein

## Form Display Order
How the fields should display on the form
* Language
* Pretty URL
* Page Title
* Short Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Blog Series
* Author
* Intro Text
* Body
* Lead Image
* Promotional Image
* Blog Topics
* Related Resources
* Recommended Content 
* Citations
* Public Use Text
* Syndicate
* Syndication Keywords
* Search Engine Restrictions
* Posted Date

## Page Display
https://hzgfzw.axshare.com/#g=1&p=blog_post
https://hzgfzw.axshare.com/#g=1&p=blog_post_tablet___mobile