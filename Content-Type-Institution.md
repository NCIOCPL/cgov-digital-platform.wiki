## Things to Discuss
* Sort Title 
  * name that overrides the Institution Name when results are sorted by name on https://www.cancer.gov/research/nci-role/cancer-centers/find)
* Region (dropdown)
  * this is a sort option on the [Find a Cancer Center page](https://www.cancer.gov/research/nci-role/cancer-centers/find). We should look at analytics data to see how many users filter by Region
* Latitude and Longitude
  * we are now using a static map. no longer needed?
* Additional Phone Numbers (will not need in future iteration; depends on content timing)
* Fax Number (same as additional phone number)
* Whether to use cardinality or separate fields for multiple phone numbers and Org heads
* Whether we can have eliminate some of the common fields (can short title and card title be prepopulated by Institution name?)

## Naming
* **Display Name:** Institution
* **Machine-readable Name:** cgov_institution 

## Description
A page to display cancer center information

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
* [Citations](Common-Fields#Citations)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
#### Institution Name

* **Field Name:** *This should be the Entity(node, media) Title*
* **Label:** Institution Name
* **Type:** *This should be the Entity(node, media) Title*
* **Required:** Yes
* **Max characters:** 255 
* **Tooltip Text:** Name of the Institution. Acts as Title (H1 heading) for the page. [Displays on: Lists, SEO best practice – 75 characters including spaces]
* **Cardinality:** 1
* **Translatable:** No

#### Parent University/Institution Name

* **Field Name:** field_parent_institution 
* **Label:** Parent University/Institution Name
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Name of the parent University or Institution.
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head 1 Name

* **Field Name:** field_org_head_name_1
* **Label:** Organization Head 1 Name
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Organization head's name.
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head 1 Title

* **Field Name:** field_org_head_title_1
* **Label:** Organization Head 1 Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Organization head's title.
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head 2 Name

* **Field Name:** field_org_head_name_2
* **Label:** Organization Head 2 Name
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Organization head's name.
* **Cardinality:** 1
* **Translatable:** No

#### Organization Head 2 Title 

* **Field Name:** field_org_head_title_2
* **Label:** Organization Head 2 Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Organization head's title.
* **Cardinality:** 1
* **Translatable:** No

#### Address Line 1

* **Field Name:** field_address_1
* **Label:** Address Line 1
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Address of the institution.
* **Cardinality:** 1
* **Translatable:** No

#### Address Line 2
* **Field Name:** field_address_2
* **Label:** Address Line 2
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Address of the institution, second line
* **Cardinality:** 1
* **Translatable:** No

#### City

* **Field Name:** field_city
* **Label:** City
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** City of the institution.
* **Cardinality:** 1
* **Translatable:** No

#### State (dropdown)

* **Field Name:** field_state
* **Label:** State 
* **Type:** Dropdown
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** State where the Institution is located. 
* **Cardinality:** 1
* **Translatable:** No

#### Zip code

* **Field Name:** field_zip_code
* **Label:** Zip Code
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Zip code of the institution 
* **Cardinality:** 1
* **Translatable:** No

#### Phone 1 Label

* **Field Name:** field_phone_label_1
* **Label:** Phone 1 Label
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Display name for the primary phone number of the institution. E.g. Main phone
* **Cardinality:** 1
* **Translatable:** No

#### Phone 1 Number

* **Field Name:** field_phone_number_1
* **Label:** Phone 1 Number
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Number of the primary phone number of the institution. (555) 555-5555 or 1-800-555-5555
* **Cardinality:** 1
* **Translatable:** No

#### Phone 2 Label

* **Field Name:** field_phone_label_2
* **Label:** Phone 2 Label
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Display name for the secondary phone number of the institution.
* **Cardinality:** 1
* **Translatable:** No

#### Phone 2 Number

* **Field Name:** field_phone_number_2
* **Label:** Phone 2 Number
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Number of the secondary phone number of the institution. (555) 555-5555 or 1-800-555-5555
* **Cardinality:** 1
* **Translatable:** No

#### Website Title 

* **Field Name:** field_website_title
* **Label:** Website Title
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** Title for institutions website
* **Cardinality:** 1
* **Translatable:** No

#### Website URL

* **Field Name:** field_website_url
* **Label:** Website URL
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** URL of the institution. Include the http:// 
* **Cardinality:** 1
* **Translatable:** No

#### Institution Type 

* **Field Name:** field_institution_type 
* **Label:** Institution Type 
* **Type:** Dropdown
* **Required:** No
* **Max characters:** 
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

## Form Display Order


## Page Display
https://publicis.invisionapp.com/d/main#/projects/prototypes/15693693