**Create Site Section Vocabulary**#173 
Approach: Creates an Out of the box Drupal taxonomy with the fields listed.
Key Consideration: Full list of fields  is still TBD


**Create Pretty URL**#174 
Approach: Create a common Pretty URL Field with the standard Cgov approach
https://github.com/NCIOCPL/cgov-digital-platform/wiki/Creating-Shared-Fields

**Validation for Pretty URL and Site Structure**#175 

Approach: A custom validation constraint will be created on a field by field basis. 

https://www.drupal.org/docs/8/api/entity-validation-api/providing-a-custom-validation-constraint


**Create Site Section**#176
* Approach:
The Site Section will be a Drupal drop down list  populated by taxonomy from #173 that contains the Site Section Name to be displayed it the left navigation.

* Key considerations for the approach
* Dependencies/blockers
	#173

**Create Path Auto** #184
Approach: Enable the Path Auto Module
Key Consideration:
			To what degree are we parsing the tail of the URL. Are we keeping” the, and, a and etc..”



The following tickets all relate to attaching the fields created above to enitites within the system. The approach will be the same.

Approach:  Attach the fields to the content type withe the standard Cgov approach https://github.com/NCIOCPL/cgov-digital-platform/wiki/Creating-Shared-Fields

Attach Site Section to Home/Landing Page Type with Validation#183 
Attach Site Section to Article Type with Validation#181 
Attach Pretty URL to Home/Landing Page Content Type with Validation #182
Attach Pretty URL to Article Content Type with Validation#180 




