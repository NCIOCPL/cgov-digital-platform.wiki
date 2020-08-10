A story ticket is more than just the initial “As a __ , I want to __  , so I can __” statement. It encompasses the entirety of the ticket, detailing the acceptance criteria, approach, and tasks.

When writing stories, there are many elements that need to be considered. A complete story ticket should cover aspects of front end views across breakpoints, back end fields and properties, translations, and analytics. 

- [Front End](#front-end)
- [Back End](#back-end)
- [Analytics](#analytics)
- [Translations](#translations)
- [Structure of Git Ticket](#structure-of-git-ticket)
- [Common Scenarios for Acceptance Criteria](#common-scenarios-for-acceptance-criteria)

## Front End

The front end includes the overall page display at every breakpoint, as well as what content elements are being displayed. 

**Elements to consider:**

- Which back end fields are being displayed
- Changes at each breakpoint 
  - Which fields are pulled, image position/display, background changes, styling changes
- Fallback content for optional fields (Is another field pulled, or is the display blank?)
- Multiple templates for the same item (for example, images can be displayed inline at multiple sizes) 
- Accessibility elements in the code (alt text, long descriptions)



### Documenting display properties

The acceptance criteria can mention styles, but specific style elements like hex codes and pixel layouts should live in separate documentation to ensure consistency. 

If an InVision comp has styles defined, the inspector mode can be used to get display details. 



## Back End

Back end changes can be either new elements, or changes to existing ones. 

**Elements to consider:** 

- Where the new field/updated field should appear
  - Can be just what appears above/below
- Specifics of the Drupal field properties
  - Field name
  - Type of field
  - if it’s required 
  - Don’t forget tooltips! 

**Drupal field properties should  be updated on the Wiki as well as the stories.**

 ### Example Drupal Field Properties

- **Field Name:** actual name in Drupal (check with Dev)
- **Label:** Title of field in CMS
- **Type**: Plain text, WYSIWYG (simple, streamlined, full), dropdown (specify options below),  upload 
- **Required:** Yes/No
- **Max characters:** Depends on type
- **Max file size:** For uploads only
- **Permitted Types:** For uploads only
- **Tooltip Text:** Tooltip that appears in CMS
- **Cardinality:** 1 (if a single choice ), or * (if infinite choices)
- **Translatable:** Yes/No - will a user be able to change this on a translation of the page?
- **Note:** Any elements that change from standard presentation of the type (Upload field without alt text, for example)



### A note about tooltips

Tooltips around upload fields are a mix of customizable text and automatically generated specs. Generally the part that specifies file quantity, size, and type are automatic. Because of differences between production and the various development environments, the max size of the upload may change. 


## Analytics

Elements to consider:

- New click events 
- Click events that are changing location
- existing analytics that will apply to new elements 

It’s helpful to note which analytics properties are new and which already exist. 



## Translations

Translations may have front and back-end implications.

Elements to consider:

- Which fields will be displayed from the spanish version of the content type
- What happens if a translation is not available (For example, if a translated page has a feature card to content that hasn’t been translated)
- Any fallback fields that might be different than the English version



## Structure of Git Ticket

- Ticket title - summary of Issue
- Story - As a [role], I want [feature], so that [benefit]
- Details - bullets for major elements of story. Can be used as overview for devs and QAs.
- Acceptance Criteria
- Resources
- Notes 
- Solutions - Prerequisites, Tasks, Technical Notes



```
## As a [role], I want [feature], so that [benefit]

> **ESTIMATE** 20

### Details

### Acceptance Criteria

​```gherkin
Scenario: [title]
  Given [context]
    And [some more context]
  When  [event]
  Then  [outcome]
    And [another outcome]
    
    ### Resources:

* Feature: JIRA Ticket #
* Mockups: *Here goes a URL to or the name of the mockup(s) in inVision*
* Web Page: *Here goes a URL to an existing web page*

### Notes

*Some complementary notes if necessary:*

* > Here goes a quote from an email

* Here goes whatever useful information can exist…

---

## Solution

### Prerequisites

- *required dependency for identifying the problem, scope and then solution for this issue*
  Short Spike Description - Issue #9999

### Tasks

Short Task Description - Issue #9999
Short Task Description - Issue #9999

### Technical Notes

- More notes, or technical nuances/direction
```


## Common Scenarios for Acceptance Criteria

### Changes by breakpoint 

- Specify the screen size as part of the “given”

```
Scenario: View infographic on a mobile device – no mobile optimized version
  Given The user is using a device with a screen at 768px or smaller
```

### Checking for code

- Write from user perspective
- can have “user views page source” as the “when”

```
Scenario: User wants to view alt text of inline infographic - has text
Given the user is viewing the desktop version infographic on a page at any template
	And the infographic has “Test alt text” in the Alt text field of the desktop file upload
When the user views the page source “alt text=“Test alt text”" appears in the source code for the image
```

```
Scenario: User wants to view accessible text -  has text (for testing)
  Given the user is viewing the infographic on a page
 	 And the infographic has content in the Accessible Text (longdesc) field 
  When the user views the  page source “img longdesc” attribute appears in the source code 
  Then the “img longdesc” attribute points to a URL that contains the media ID (e.g. /media/923228/long-description) 
```

### Looking at translation

- Add a “background” before the scenario that states language setting

```
Background
  Given that language is set to “ES”
```

