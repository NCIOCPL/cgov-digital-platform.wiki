## Naming
* **Display Name:** Event
* **Machine-readable Name:** cgov_event

## Description
A page to provide specific information about an event, including date(s), time, location, and description of the event.

## Fields

### Common Fields
Common Fields:
* [Event Title](Common-Fields#Page-Title)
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
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions) - default to include in search

### Local Fields
#### Event Group 
This field is not displayed on the front end. It is displayed as a meta data value in the head section of the page, which is then used in analytics.
* **Field Name:** field_event_group
* **Label:** Event Group
* **Type:** Structured Taxonomy by Microsite, dropdown list that displays available options within the Event Group taxonomy structure.
* **Required:** Yes
* **Tooltip Text:** Select the event groups for which your event is associated.
* **Cardinality:** 1
* **Translatable:** Yes
#### Event Series 
This should be an h4. If nothing is in this field, do not display (and adjust spacing accordingly). It is also displayed as a meta data value in the head section of the page, which is then used in analytics.
* **Field Name:** field_event_series
* **Label:** Event Series
* **Type:** Free Form Taxonomy by Microsite, autosuggest drop down (this is not an "official" taxonomy, but stores terms that are added; when a user begins typing letters of a stored term, autosuggest will kick in)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** Begin typing event series and if applicable, select series from autosuggest dropdown.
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
* **Tooltip Text:** If checked, times will be hidden. Only applies to single-day events. Multi-day events have times hidden by default.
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

#### Room 
* **Field Name:** field_room
* **Label:** Room
* **Type:** Text (plain)
* **Required:** No
* **Max Characters:** 
* **Tooltip Text:** Displays only what is entered in this field. Include the word "Room" if you would like that to display (e.g., "Room 7E032")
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

## Meta Data
### Common Metadata
TBD
### Local Metadata
TBD

## Form Display Order
* Site Section
* Pretty URL
* Event Title
* Browser Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Event Group
* Event Series
* Event Start Date & Time
* Event End Date & Time
* All Day Event
* Venue
* Room
* City/State/Country
* Body
* Lead Image
* Promotional Image
* Related Resources
* Search Engine Restrictions (defaults to include in search)

## Page Display
Event page: https://lm1a12.axshare.com/#g=1&p=event_page
We will set the limit to 10 events per page on the current and past events pages.