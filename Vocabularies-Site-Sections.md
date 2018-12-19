## Naming
* **Display Name:** Site Sections
* **Machine-readable Name:** cgov_site_sections

## Description
Defines the sections of the website, which inform the URL. 
* Main Nav Desktop primary navigation (elements in the black bar)
* Megamenu is what shows up when you hover
* Section Nav is desktop left nav / tongue on mobile
* Mobile navigation = hamburger
* Site sections is the complete taxonomy
  * A site section is equivalent to a folder or navon in Percussion

## Local Fields
### Site Section Name*
This is the name field
* **Field Name:** *This should be the Entity(node, media) Title*
* **Label:** Site Section Name
* **Type:** *This should be the Entity(node, media) Title*
* **Required:** Yes
* **Max characters:** 100
* **Tooltip Text:** The name for this section of the site. This should be a unique title. [Displays in left navigation (if selected to display)]
* **Cardinality:** 1
* **Translatable:** Yes


### Navigation Label Override 
Used as an override to the Navigation Name, to be displayed in the left navigation
* **Field Name:** navigation_label
* **Label:** Navigation Label
* **Type:** Text (plain)
* **Required:** No
* **Max characters:** 75
* **Tooltip Text:** Left navigation label to override the Navigation Name. 
* **Cardinality:** 1
* **Translatable:** No

### Pretty URL 
Used as the "tail" of the URL. When building URL aliases for the section, the parent section's pretty URL path is pre-pended to this. If empty, then the page inherits the parent section's pretty URL path as its alias.

* **Field Name:** 
* **Label:** Pretty URL
* **Type:**
* **Max Characters:** 100
* **Required:** No
* **Validation Rules:**
  * No capital letters
  * Only allows 0-9, a-z, and - (dash)
  * When preceded by the parent section's pretty URL path, the full alias must be unique within the site
    * This includes validating against any microsite (future requirement)
    * Note: will need to check if a page on the site already exists with this same pretty URL and lives within this parent section
    * Further refinements will need to be made to previous rule 
* **Cardinality:** 1
* **Translatable:** No


### Section Nav Root
* **Field Name:** 
* **Label:** Section Nav Root
* **Type:**
* **Max Characters:** 
* **Required:** 
* **Validation Rules:**
* **Cardinality:**
* **Translatable:** 

### Number of Levels to Display
* **Field Name:** 
* **Label:** Number of Levels to Display
* **Type:**
* **Max Characters:** 
* **Required:** 
* **Validation Rules:**
   * If section is set as nav root, default to dipslay 5 levels deeper
      * User has the ability to edit this number to be less than 5
   * If section is not set as nav root, do not show this option to set # of levels to display
* **Cardinality:**
* **Translatable:** 

### Show in Navigation
* **Field Name:** 
* **Label:** Show in Navigation
* **Type:**
* **Max Characters:** 
* **Required:** 
* **Validation Rules:**
   * Default to none selected
   * Options:
      * Hide in Main Nav
      * Hide in Section Nav
      * Hide in Mobile Nav
* **Cardinality:**
* **Translatable:** 

### Landing Page *
* **Field Name:** 
* **Label:** Landing Page
* **Type:**
* **Max Characters:** 
* **Required:** Yes
* **Validation Rules:**
* **Cardinality:**
* **Translatable:** 

### Main Nav Root - set one time, per microsite

### Megamanu Contents

### Set Breadcrumb Root (current "nav landing page")

### For site section:
* Section Nav Root (a checkbox).  This starts the section navigation at the selected root.  Should default to being unchecked
* How many levels deep should be shown (default to 5, change be changed to less than 5).  

**The "landing page" for a section will be the page in the system that has that site section and no pretty URL.**
  * Pages that do not have their own site section (will be assigned to their parent site section) will (by default of not having a site section) not show in navigation. If the pretty URL is left blank, the system should provide a validation error for Pretty URL Name -- pretty URL must be unique within the folder and not include any HTML encoded characters) 


## Form Display Order
How the fields should display on the form


## Page Display

## Note: Site Sections should NOT be translated

### Section Navigation Rules
* If a Site Section does not have a "Landing Page" then the Site Section will not show in any navigation.
  * Additionally none of its children will not show in navigation as well.
* 

### Main Navigation Rules

### Mobile Navigation Rules

### BreadCrumb Rules
* Do not display empty site sections in the breadcrumbs - Breadcrumbs only shows actual pages assigned to site section
