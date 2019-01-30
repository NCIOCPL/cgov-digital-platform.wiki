## Things to Discuss
* Whether we can eliminate some of the common fields (can short title and card title be prepopulated by Institution name?)
* Content updates are very slowly rolling in from stakeholders. They are removing content from many of the unique fields. It seems unlikely that ODDC will receive all content updates before March. Should we build out all unique fields and know they will later be unused or is there another approach to take? We should choose the option with the lowest/easiest LOE.

## Naming
* **Display Name:** Cancer Center
* **Machine-readable Name:** cgov_cancer_center 

## Description
A page to display cancer center information.

## Fields
### Common Fields
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Posted Date](Common-Fields#Content-Dates)
* [Updated Date](Common-Fields#Content-Dates)
* [Reviewed Date](Common-Fields#Content-Dates)
* [Date Display Mode](Common-Fields#Content-Dates)
* [Body](Common-Fields#Body)
* [Lead Image](Common-Fields#Lead-Image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Related Resources](Common-Fields#Related-Resources)
* [Syndicate](Common-Fields#syndicate) - default unchecked
* [Syndication Keywords](Common-Fields#syndication-keywords)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
#### Institution Name*

* **Field Name:** *This should be the Entity(node, media) Title*
* **Label:** Institution Name
* **Type:** *This should be the Entity(node, media) Title*
* **Required:** Yes
* **Max characters:** 255 
* **Tooltip Text:** Name of the Institution. Acts as Title (H1 heading) for the page. [Also Displays on:  Lists., SEO best practice:  – 75 characters, including spaces]
* **Cardinality:** 1
* **Translatable:** No

#### Sort Title
* **Field Name:** field_sort_title
* **Label:** Sort Title
* **Type:** Text (plain)
* **Required:** No
* **Max Characters:** 255
* **Tooltip Text:** Name that will override the Institution Name when results are sorted alphabetically.
* **Cardinality:** 1
* **Translatable:** No

#### Parent University/Institution Name

* **Field Name:** field_parent_institution 
* **Label:** Parent University/Institution Name
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 255
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head Name

* **Field Name:** field_org_head_name
* **Label:** Organization Head Name
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head Title

* **Field Name:** field_org_head_title
* **Label:** Organization Head Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### Address Line 1

* **Field Name:** field_address_1
* **Label:** Address Line 1
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### Address Line 2
* **Field Name:** field_address_2
* **Label:** Address Line 2
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### City

* **Field Name:** field_city
* **Label:** City
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### State

* **Field Name:** field_state
* **Label:** State 
* **Type:** Dropdown
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### Zip code

* **Field Name:** field_zip_code
* **Label:** Zip Code
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** [n/a - tool tip text is not needed here]
* **Cardinality:** 1
* **Translatable:** No

#### Region
This is a sort option on the [Find a Cancer Center page](https://www.cancer.gov/research/nci-role/cancer-centers/find). 

* **Field Name:** field_region
* **Label:** Region
* **Type:** Dropdown
  * Dropdown Values:
    * East North Central
    * East South Central
    * Mid-Atlantic
    * Mountain
    * New England
    * Pacific
    * South Atlantic
    * West North Central
    * West South Central
* **Required:** No
* **Cardinality:** 1
* **Translatable:** No

#### Phone 1 Label

* **Field Name:** field_phone_label_1
* **Label:** Phone 1 Label
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** Display name for the primary phone number of the institution. E.g. Main phone
* **Cardinality:** 1
* **Translatable:** No

#### Phone 1 Number

* **Field Name:** field_phone_number_1
* **Label:** Phone 1 Number
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** Number of the primary phone number of the institution. Phone numbers should only use dashes, no parentheses. Extensions should be indicated with a comma and then ext. 555-555-5555, ext. 555     1-800-555-5555
* **Cardinality:** 1
* **Translatable:** No

#### Phone 2 Label

* **Field Name:** field_phone_label_2
* **Label:** Phone 2 Label
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** Display name for the secondary phone number of the institution.
* **Cardinality:** 1
* **Translatable:** No

#### Phone 2 Number

* **Field Name:** field_phone_number_2
* **Label:** Phone 2 Number
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** Phone numbers should only use dashes, no parentheses. Extensions should be indicated with a comma and then ext. 555-555-5555, ext. 555      1-800-555-5555
* **Cardinality:** 1
* **Translatable:** No

#### Website Title 

* **Field Name:** field_website_title
* **Label:** Website Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 100
* **Tooltip Text:** Title for institutions website. Should be descriptive (Institution Name website)
* **Cardinality:** 1
* **Translatable:** No

#### Website URL

* **Field Name:** field_website_url
* **Label:** Website URL
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 255
* **Tooltip Text:** URL of the institution. Include the http:// 
* **Cardinality:** 1
* **Translatable:** No

#### Institution Type 
Displays below title of page (institution name). See wireframe link at the bottom of the page.

* **Field Name:** field_institution_type 
* **Label:** Institution Type 
* **Type:** Dropdown (user can only select one of the following options)
  * Cancer Center
  * Comprehensive Cancer Center
  * Basic Laboratory Cancer Center
* **Required:** No
* **Max characters:** 50
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order

* Institution Name
* Sort Title
* Short Title
* Card Title
* Browser Title
* Meta Description
* List Description
* Feature Card Description

* Parent University/Institution Name 
* Institution Type 
* Organization Head Name
* Organization Head Title
* Address Line 1
* Address Line 2
* City
* State
* Zip code
* Phone 1 Label
* Phone 1 Number
* Phone 2 Label
* Phone 2 Number
* Website Title 
* Website URL

* Body
* Lead Image
* Promotional Image
* Posted Date
* Updated Date
* Reviewed Date
* Date Display Mode
* Syndicate (defaults to unchecked)
* Syndication Keywords 
* Search Engine Restrictions
* Related Resources
* Pretty URL

## Page Display
https://publicis.invisionapp.com/d/main#/projects/prototypes/15693693
**note: Disregard Organization Head Two Name & Title from the wireframe.** Currently these fields are empty (no content) so they are not needed.

### Deprecated Fields
* Latitude and Longitude
  * we are now using a static map. no longer needed?
