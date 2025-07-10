# Blog Topics Bundle

[Back to entity type](cm-doc-content-entity-taxonomy_term)

## Basic Information

* **Bundle ID:** `cgov_blog_topics`
* **Label:** Blog Topics
* **Description:** No description available

## Fields

* name
  * **Display Label:** Name
  * **Type:** string
  * **Description:** No description
  * **Required:** Yes
  * **Cardinality:** 1
  * **Translatable:** Yes

* description
  * **Display Label:** Description
  * **Type:** text_long
  * **Description:** No description
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes

* weight
  * **Display Label:** Weight
  * **Type:** integer
  * **Description:** The weight of this term in relation to other terms.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** No

* parent
  * **Display Label:** Term Parents
  * **Type:** entity_reference
  * **Description:** The parents of this term.
  * **Required:** No
  * **Allowed taxonomy_term Types:**
    * [cgov_blog_topics](cm-doc-entity-taxonomy_term-cgov_blog_topics)
  * **Cardinality:** Unlimited
  * **Translatable:** No

* field_owner_blog
  * **Display Label:** Owner Blog
  * **Type:** entity_reference
  * **Description:** No description
  * **Required:** Yes
  * **Allowed node Types:**
    * [cgov_blog_series](cm-doc-entity-node-cgov_blog_series)
  * **Cardinality:** 1
  * **Translatable:** Yes

* field_topic_pretty_url
  * **Display Label:** Pretty URL
  * **Type:** string
  * **Description:** Used as the last segment of a taxonomy term URL. Leave blank if page is the designated landing page in the site section. Do not include slash (/). All lowercase, with no spaces; use hyphens to separate words.
  * **Required:** No
  * **Cardinality:** 1
  * **Translatable:** Yes



---

*Generated on: 2025-07-10 11:25:30 EDT*
