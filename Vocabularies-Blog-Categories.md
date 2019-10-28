## Naming
* **Display Name:** Blog Topics
* **Machine-readable Name:** cgov_blog_topics
* **Migration Rule:** The source of this will be navtree and navon

## Description
Every blog series can have its own set of Blog Topics.  This allows users to "tag" blog posts within a series to appear on the blog topic pages (with links in the right nav appearing for each topic)


## Local Fields
### Name*
This is the name field
* **Field Name:** *This should be the Entity(node, media) Name*
* **Label:** Name
* **Type:** *This should be the Entity(node, media) Name*
* **Required:** Yes
* **Max characters:** 100
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes

### Pretty URL
This is the name field
* **Field Name:** pretty_url
* **Label:** Pretty URL
* **Type:** 
* **Required:** No
* **Tooltip Text:** 
Used as the last segment of a taxonomy term URL. Leave blank if page is the designated landing page in the site section. Do not include slash (/). All lowercase, with no spaces; use hyphens to separate words.
* **Cardinality:** 1
* **Translatable:** Yes

### Owner Blog
The blog series that owns the category
* **Field Name:** 
* **Label:** Owner Blog
* **Type:** Single Select
* **Required:** Yes
* **Cardinality:** 1
* **Translatable:** Yes


### Description
This is the "intro text" that appears on each topic page.
* **Field Name:** ?
* **Label:** Description
* **Type:** Simple WYSIWYG
* **Required:** No
* **Cardinality:** 1
* **Translatable:** Yes

## Form Display Order
How the fields should display on the form


## Page Display
For each blog post, once a user selects a blog series, only the categories/topics associated with that blog series should appear as options for the user to select the topics.

If a blog post is then translated to Spanish, the corresponding Spanish topic(s) should be auto-selected (or pre-populated) in the spanish translation of that blog post.  
* If for some reason, no spanish translation exists for that topic, nothing should be selected.

## Taxonomy Rules
* Scenarios for allowing deletion of a blog topic:
  * Blog topics can be deleted at any time -- if a topic is deleted, all blog posts tagged with that topic would be untagged (the warning message in Drupal is good as is), and:
    * The topic no longer appears in the Blog Topics field as an option to select on the blog post content type 
    * All blog posts that were tagged with the topic would be untagged
    * The topic page would be removed from the system and the sitemap and no longer appear in the right nav on the blog series page
    * If the blog topic had a spanish translation, the same rules as above would apply to the spanish content
  * Only site admins should be allowed to delete blog topics (not blog managers)
* If a user reverts a blog post node back to a previous version, and the associated blog topic has been deleted from the system, the topic should not be selected on the node, and users can optionally select a different topic or topics.
