## Naming
* **Display Name:** Event
* **Machine-readable Name:** cgov_event

## Description

## Fields

### Common Fields
Common Fields:
* [Event Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Site Section](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Vocabularies-Site-Sections) 
* [Body Field](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Common-Fields#body) 
   * Full WYSIWYG
* [Lead Image](Common-Fields#Lead-Image)
* [Promotional Image](Common-Fields#Promotional-Image)
* [Related Resources](Common-Fields#Related-Resources)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Local Fields
#### Event Series 
This should be an h4. If nothing is in this field, do not display (and adjust spacing accordingly). 
* **Field Name:** field_event_series
* **Label:** Event Series
* **Type:** Free Form Taxonomy by Microsite, autosuggest drop down (this is not an "official" taxonomy, but stores terms that are added; when a user begins typing letters of a stored term, autosuggest will kick in)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes


#### Event Start Date & Time*
* **Field Name:** field_event_start_date
* **Label:** Event Start Date & Time
* **Type:** Date (date & time)
* **Required:** Yes
  * Defaults to current date and time
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

#### Event End Date & Time*
* **Field Name:** field_event_end_date
* **Label:** Event EndDate & Time
* **Type:** Date (date & time)
* **Required:** Yes
  * Defaults to current date and time
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** No

#### All Day Event 
* **Field Name:** field_all_day_event
* **Label:** All Day Event?
* **Type:** Checkbox
* **Required:** No
  * Defaults to unchecked
* **Tooltip Text:** If checked, times will be hidden
* **Cardinality:** 1
* **Translatable:** No

#### Venue 
* **Field Name:** field_venue
* **Label:** Venue
* **Type:** Free Form Taxonomy by Microsite, autosuggest drop down (this is not an "official" taxonomy, but stores terms that are added; when a user begins typing letters of a stored term, autosuggest will kick in)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** Begin typing location of event and if applicable, select venue from autosuggest dropdown. 
* **Cardinality:** 1
* **Translatable:** Yes

#### Room Number
* **Field Name:** field_room_number
* **Label:** Room Number
* **Type:** Text (plain)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** 
* **Cardinality:** 1
* **Translatable:** Yes

#### City/State/Country 
* **Field Name:** field_city_state
* **Label:** City/State/Country
* **Type:** Text (plain)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** 
* **Cardinality:** 1 
* **Translatable:** Yes

### Event Functionality 
#### Generate Outlook Event
#### Add to Outlook Button

## Form Display Order
* Site Section
* Pretty URL
* Event Title
* Short Title
* Card Title
* Browser Title
* Meta Description
* List Description
* Feature Card Description
* Event Series
* Event Start Date & Time
* Event End Date & Time
* All Day Event
* Venue
* Room Number
* City/State/Country
* Body
* Lead Image
* Promotional Image
* Related Resources
* Search Engine Restrictions

## Page Display
Event page: https://lm1a12.axshare.com/#g=1&p=event_page

## [Events Landing Page](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Event-Landing-Page)
On the landing page, display upcoming and past events by start date in ascending order.
### Views Variation
* Previous Events
* Upcoming Events
* Filter by tag (FUTURE)
### View Functionality
#### RSS Feed 