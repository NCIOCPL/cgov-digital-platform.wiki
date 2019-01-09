## Naming
* Display Name: Blog Series
* Machine Name: cgov_blog_series

## Description
Landing page for a specific blog. Below the blogs' banner is a dynamic listing (in reverse chronological order) of posts. The number of blog posts to display on the landing page is set in the blog series. Once that number is reached, the blog series will use pagination.

Like other navigational pages on Cancer.gov, the blog series does not display left navigation. It does, however, have a right rail. At the very least, the right rail will include an Archive (by year only for most; by month for Cancer Currents). The right rail can also display Featured Posts (up to 3; will display on the blog series and each individual blog post) as well as Categories, should the blog have them.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Public Use Text](Common-Fields#Public-Use)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields for This Content Type
#### Allow Comments 
Used for SEO (this would be different from description, since it's for advertising our content within search engines)
  * **Field Name:** field_allow_comments
  * **Label:** Allow Comments 
  * **Type:** Checkbox
  * **Required**: 
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** 
#### Blog Series Shortname
  * **Field Name:** field_blog_series_shortname
  * **Label:** Blog Series Shortname
  * **Type:** Text (plain)
  * **Required**: 
  * **Max Characters:** 
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** Yes
#### Number of Posts to Display
  * **Field Name:** field_num_display_posts
  * **Label:** Number of Posts to Display
  * **Type:** 
  * **Required**: 
  * **Max Characters:** 
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** 
#### About Blog
  * **Field Name:** field_about_blog
  * **Label:** About Blog
  * **Type:** Streamlined WYSIWYG
  * **Required**: 
  * **Max Characters:** 
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** Yes
#### Feedburner URL
  * **Field Name:** field_feedburner_url
  * **Label:** Feedburner URL
  * **Type:** Link
  * **Required**: 
  * **Tooltip Text:**
  * **Cardinality:** 1
  * **Translatable:** 
#### Recommended Content Header (aka clickbait header)
This is the text that appears on blog posts in the blog series, above Recommended Content (see the bottom of [this Cancer Currents blog post](https://www.cancer.gov/news-events/cancer-currents-blog/2018/youth-vaping-high-nicotine-levels) as an example — the Feature Cards Header is "Recommended from NCI")
  * **Field Name:** field_recommended_content_header
  * **Label:** Recommended Content Header
  * **Type:** 
  * **Required**: 
  * **Max Characters:** 
  * **Tooltip Text:** Header that displays above Recommended Content added to the bottom of blog posts in this blog series
  * **Cardinality:** 
  * **Translatable:** 
#### Banner Image (aka Body Header slot)
  * **Field Name:** field_banner_image
  * **Label:** Banner Image 
  * **Type:** 
  * **Required**: 
  * **Max Characters:** 
  * **Tooltip Text:**
  * **Cardinality:** 
  * **Translatable:** 

## Form Display Order
How the fields should display on the form
* Page Title
* Browser Title
* Short Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Blog Series Shortname
* Number of Posts to Display
* Allow  Comments (checkbox)
* About Blog (streamlined wysiwyg)
* Pretty URL (group with selecting site section?)
* Feedburner URL
* Recommended Content Header
* Banner Image 
* Promotional Image
* Public Use Text
* Search Engine Restrictions 


## Page Display