
## Scenario 1
User modifies the pretty url field of a Site Section's landing page

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct url in the navigation and that link does not result in a 404.

## Scenario 2
User modifies the site section field of a Site Section's landing page

### Acceptance Criteria:
* The section navigation (on all pages of the *previous* parent section) will display the correct url in the navigation and that link does not result in a 404.
* The new page will display the section navigation of the NEW parent

## Scenario 3
User modifies the name of a Site Section with no navigation label set

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct name in the navigation.

## Scenario 4
User modifies the name of a Site Section with a navigation label set

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct name in the navigation.

## Scenario 5
User adds a navigation label to a Site Section

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct name in the navigation.

## Scenario 6
User modifies a navigation label of a Site Section

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct name in the navigation.

## Scenario 7
User chooses a new landing page for a Site Section where it currently has one

### Acceptance Criteria:
* The section navigation (on all pages of that section) display the correct url in the navigation and that link does not result in a 404.
* NOTE: The displayed text for that navigation item should not change.

## Scenario 8
User sets a landing page of a Site Section where it did not have one before

### Acceptance Criteria:
* The section navigation (on all pages of that section) should now display the navigation item with the correct url.
* The link does not result in a 404.

## Scenario 9
User removes a landing page of a Site Section

### Acceptance Criteria:
* The section navigation (on all pages of that section) should no longer display the navigation item.

## Scenario 10
User changes the weight (reorders) of a site section

## Scenario 11
User sets the Site Section to be a Section nav root

## Scenario 11
User sets the Site Section to no longer be a Section nav root

## Scenario 12
User changes the parent of a Site Section

## Scenario 13
User marks a Site Section, that is displaying in a site section, to "Hide in section nav"

## Scenario 14
User unselects "Hide in section nav" on a Site Section (where the site section *could* appear in nav)

## Scenario 15
User marks a Site Section, that is marked as Section nav root, to "Hide in section nav"

## Scenario 16
User changes the number of levels to display

## Scenario 17
User changes the Site Section's pretty url

>_**NOTE:**_ Due to a bug in updating site sections, this scenario will not work correctly. (All of the URLs in the menu will be incorrect)


## Bad Scenarios
* User unselects "Hide in section nav" on a Site Section (where the site section could NOT appear in nav)

 
