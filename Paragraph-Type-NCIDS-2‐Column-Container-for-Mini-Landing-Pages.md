An NCIDS Two-Column Container component is a section for featuring content on an NCIDS Mini Landing Page which aligns two different content items horizontally to relate content and improve user scroll depth.

NCIDS Two-Column Containers are placed inside the Contents field of Mini Landing Pages with the NCIDS style.

## Properties

* **Display Name**: NCIDS 2-Column Container
* **Machine-readable Name**: ncids_mlp_two_column_container
* **Description**: NCIDS 2-Column Container Component for Mini Landing Pages

### Allowable Contents

* [NCIDS Content Block](block-type-ncids-content-block)
* [NCIDS Feature Cards](paragraph-type-ncids-feature-card)
  * [NCIDS Feature Card Internal](paragraph-type-ncids-feature-card#ncids-feature-card-internal)
  * [NCIDS Feature Card External](paragraph-type-ncids-feature-card#ncids-feature-card-external)
  * [NCIDS Feature Card Multimedia](paragraph-type-ncids-feature-card#ncids-feature-card-media)
* [NCIDS Summary Box](paragraph-type-ncids-summary-box)
* [Raw HTML Content](Block-Type-Raw-HTML-Content-Blocks)

## Fields

###
### 2-Column Container Display

* **Field Name:** field_two_column_container_display
* **Label:** 2-Column Container Display
* **Type**: Dropdown
  * 50/50 (value: `two_column_container_50_50`)
  * 66/33 (value: `two_column_container_66_33`)
* **Required:** Yes
* **Max characters:** N/A
* **Tooltip Text:** Sets the display for two columns, in either a 50/50 split or 2/3 on the left and 1/3 on the right (66/33 option).
* **Cardinality:** 1
* **Translatable:** No

### Left Container

* **Field Name:** field_left_container
* **Label:** Left Container
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
  * **Allowed Types:**
    * [NCIDS Content Block](block-type-ncids-content-block)
    * [NCIDS Feature Cards](paragraph-type-ncids-feature-card)
      * [NCIDS Feature Card Internal](paragraph-type-ncids-feature-card#ncids-feature-card-internal)
      * [NCIDS Feature Card External](paragraph-type-ncids-feature-card#ncids-feature-card-external)
      * [NCIDS Feature Card Multimedia](paragraph-type-ncids-feature-card#ncids-feature-card-media)
    * [NCIDS Summary Box](paragraph-type-ncids-summary-box)
    * [Raw HTML Content](Block-Type-Raw-HTML-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The left container within the 2-column container.
* **Cardinality:** 1
* **Translatable:** No


### Right Container

* **Field Name:** field_???
* **Label:** ???
* **Type:** Paragraphs
  * Using Asymmetrical Translation Widget
    * [NCIDS Content Block](block-type-ncids-content-block)
    * [NCIDS Feature Cards](paragraph-type-ncids-feature-card)
      * [NCIDS Feature Card Internal](paragraph-type-ncids-feature-card#ncids-feature-card-internal)
      * [NCIDS Feature Card External](paragraph-type-ncids-feature-card#ncids-feature-card-external)
      * [NCIDS Feature Card Multimedia](paragraph-type-ncids-feature-card#ncids-feature-card-media)
    * [NCIDS Summary Box](paragraph-type-ncids-summary-box)
    * [Raw HTML Content](Block-Type-Raw-HTML-Content-Blocks)
* **Required:** No
* **Max characters:** N/A
* **Tooltip Text:** The right container within the 2-column container.
* **Cardinality:** 1
* **Translatable:** No

### Form Display Order

* 2-Column Container Display
* Left Container
* Right Container