# Cancer Center Regions Bundle

[Back to entity type](cm-doc-content-entity-taxonomy_term)

## Basic Information

* **Bundle ID:** `cgov_cancer_center_regions`
* **Label:** Cancer Center Regions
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
    * [cgov_cancer_center_regions](cm-doc-entity-taxonomy_term-cgov_cancer_center_regions)
  * **Cardinality:** Unlimited
  * **Translatable:** No



---

*Generated on: 2025-07-10 11:25:30 EDT*
