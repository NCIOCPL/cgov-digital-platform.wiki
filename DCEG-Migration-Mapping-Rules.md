## DCEG Content Block on Biography
  * The Information for Journalists content block (content ID: 303494) should migrate to field_bio_press_info on the Biography content type only. Any Biography that this content block is used on should have field_bio_press_info selected as Display.


## Lists migrating to mini Landing

* For content items with one or more genList slotted in to the body that are migrating to Mini Landing Page, the lists should become lists on the new mini landing page.
  * Depending on the template the list is using, the "title" field of the content item should or shouldn't import, and the list style should change. 
    * genSnList_NoTitle_Wide_Desc( 1608) - Title and description, do not import Title field
    * genSnList_NoTitle_Wide_NoDesc( 1610) - Compact list, do not import Title field
    * genSnList_Wide_Desc( 1506) - Title and description, import title
    * genSnList_Wide_NoDesc( 1508) -  Compact list, import title


## GenContent Slotted to Content Block

* For content that has a genContentBlock slotted into genSlotBody and is becoming a Mini Landing Page, the content of the genContentBlock should become a content block on the new page, in the first position. 


## Biography Images to Media Library

* For biographies, the image in img1 need to be imported into the media library, and mapped to the new biography field_image_promotional field. 


## Create new taxonomies for Biographies and Events
* The biography Campus is a drop down and the event Venue is an autocomplete. Please set up taxonomies for both: 

Event Venues
	- NCI Shady Grove
	- NIH Bethesda
	- NCI Frederick 
	- NCI Advanced Technology Research Facility

Biography Campus
	- NCI Shady Grove Campus
	- NIH Bethesda Campus
	- NCI Frederick Campus
NCI Advanced Technology Research Facility