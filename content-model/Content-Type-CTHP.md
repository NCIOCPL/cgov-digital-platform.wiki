## Items to Discuss
* Should we make the Overview into a CTHP card (instead of using the body field)?

### Things to deprecate 
* CDR Definition ID
* Definition Title
* CDR Definition Character Limit
* Tagline
* CTHP Multimedia Slot (this was used when we had a full width overview, which we no longer have)
* Body slot?

## Naming
* **Display Name:** Cancer Type Homepage
* **Machine-readable Name:** cgov_cthp

## Description
Pathway to specific cancer type information for patients and health professionals. Includes links to information about treatment, causes & prevention, screening, statistics, and research, when applicable.

## Fields
### Common Fields
* [Page Title](Common-Fields#Page-Title)
* [Short Title](Common-Fields#Short-Title)
* [Card Title](Common-Fields#Card-Title)
* [Browser Title](Common-Fields#Browser-Title)
* [Meta Description](Common-Fields#Meta-Description)
* [List Description](Common-Fields#List-Description)
* [Feature Card Description](Common-Fields#Feature-Card-Description)
* [Pretty URL](Common-Fields#Pretty-URL)
* [Body Text](Common-Fields#Body) -- if we decide to change overview to become a card, we would remove this field
* [Promotional Image](Common-Fields#Promotional-Image)
* [Search Engine Restrictions](Common-Fields#Search-Engine-Restrictions)

### Unique Fields to This Content Type
#### Audience Toggle 
* **Field Name:** audience_toggle
* **Label:** Audience Toggle
* **Required:** Yes
* **Type:** Dropdown
  * defaults to Patient, with the option to change to Health Professional
* Tooltip Text: n/a
* **Cardinality:**
* **Translatable:** Yes

#### CTHP Guide Card 
* **Field Name:** field_cthp_guide_card
* **Label:** CTHP Guide Card
* **Type:** Paragraph 
* **Required:** No
* **Tooltip Text:**
* **Types that can be added to the paragraph and their fields**:
  * CTHP Guide Card Title (text field)
  * CTHP Guide Card Theme (dropdown field)
    * Dropdown Values:
      * Treatment (CSS Class: cthp-treatment)
      * Research  (CSS Class: cthp-research)
      * Causes & Prevention (CSS Class: cthp-causes)
      * Screening (CSS Class: cthp-screening)
      * Genetics (CSS Class: cthp-genetics)
      * Survival Rates & Prognosis (CSS Class: cthp-survival)
      * General Resources on Coping (CSS Class: cthp-general)
      * Overview 
      * Pink Feature 
      * Yellow Feature 
  * CTHP Guide Card Description Field (Streamlined WYSIWYG)
  * RAW HTML Container
  * CTHP Guide Card Container:
      * PDQ Links
        * PDQ Link Heading (text field)         
        * Ability to add multiple links to PDQ Cancer Info Summary content type
      * View More Information
        * Works like related resources, allows any content type to be linked to
        * On the front-end, if there is only one link, we do not display a dropdown.  If there are multiple links, this displays the View More Information label, and hides the links in a dropdown, viewable with a carrot.
* **Validation:** When no guide card references exist, a editable text field is needed to display that there is no information (e.g. causes and prevention).  If this text field is populated, we also don't display the PDQ Link Heading.
* **Cardinality:**
* **Translatable:** Yes
* Allows 2 types of containers:
    * RAW HTML Container
    * CTHP Guide Card Container:
      * Need to be able to select multiple references.  Need two sections:
        * PDQ Links:
          * PDQ Link Heading (text field)
          * Ability to add multiple links to PDQ Cancer Info Summary content type
        * View More Information
          * Works like related resources, allows any content type to be linked to
          * On the front-end, if there is only one link, we do not display a dropdown.  If there are multiple links, this displays the View More Information label, and hides the links in a dropdown, viewable with a carrot.

#### CTHP Feature Card
* **Field Name:** field_cthp_feature_card
* **Label:** CTHP Feature Card
* **Type:** Paragraph 
* **Required:** No
* **Tooltip Text:**
* **Types that can be added to the paragraph and their fields**:
  * CTHP Feature Card Title (text field)
  * CTHP Feature Card Theme (dropdown)
    * Dropdown Values:
      * Treatment (CSS Class: cthp-treatment)
      * Research  (CSS Class: cthp-research)
      * Causes & Prevention (CSS Class: cthp-causes)
      * Screening (CSS Class: cthp-screening)
      * Genetics (CSS Class: cthp-genetics)
      * Survival Rates & Prognosis (CSS Class: cthp-survival)
      * General Resources on Coping (CSS Class: cthp-general)
      * Overview 
      * Pink Feature 
      * Yellow Feature 
* **Cardinality:**
* **Translatable:** Yes
  * Allows:
    * RAW HTML Container
    * Featured Content Container:
      * Only allows one piece of content to be featured. 
        * This pulls the panoramic image from the selected content type
        * This also allows multimedia to be selected (and videos should play inline if added)

#### CTHP Research Card
* **Field Name:** field_cthp_research_card
* **Label:** CTHP Research Card
* **Type:** Paragraph 
* **Required:** No
* **Tooltip Text:**
* **Types that can be added to the paragraph and their fields**:

  * Allows a user to add a cancer research page, and have it appear as a card.
* Display Rules:
  * Displays the "Research" title for the Research Card and the cthp-research theme as the background color for the heading
    * Display the title as "Investigación" for a spanish CTHP
  * Display the top 4 items that have been added to the selected Cancer Research Page
    * Display as many as are available (either 1, 2, or 3) if 4 items have not been added
    * Display the Short Title for each item from the Cancer Research content type on the Research Card
    * Display a hardcoded "View more research" link below the items on the Research card that links to the Cancer Research Page
      * Display the link as "Ver más investigaciones" when viewing a spanish CTHP
    * Display the card as blank if no items have been added to the Cancer Research content type

* **Cardinality:**
* **Translatable:** Yes

## Form Display Order
How the fields should display on the form
* Page Title
* Browser Title
* Short Title
* Card Title
* Meta Description
* List Description
* Feature Card Description
* Pretty URL (group with selecting site section?)
* Body
* CTHP cards
* Lead Image
* Promotional Image
* Content Dates
* Date Display Mode
* Public Use Text (default to unchecked)
* Syndicate 
* Syndication Keywords
* Search Engine Restrictions

## Page Display

