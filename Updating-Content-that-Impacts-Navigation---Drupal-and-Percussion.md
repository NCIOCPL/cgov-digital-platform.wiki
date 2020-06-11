When a content change necessitates a change to navigation, there are multiple steps that need to be taken to make sure that everything appears correctly.

## Considerations

There are several areas of navigation that are driven by different systems.

### Websites

Cancer.gov and the microsites 

- Desktop left navigation and breadcrumbs - Drupal site sections

- Desktop mega menus - Drupal block library

- Mobile menu - Drupal site sections

### App modules

App modules like search and resources for researchers are still pulling from Percussion.

- Desktop left navigation and breadcrumbs - n/a
- Desktop mega menus - Percussion blocks
- Mobile menu - Percussion folder structure/navons
  - mobile navigation on microsites only show the very top level, so don't need to be updated for sub-pages



#### DCEG and Percussion

DCEG is an exception - all of DCEG app module naviation is run by a single block of HTML in a cancer.gov file

​	CancerGov / dceg-search-results







## Scenario - Adding a Page

If adding a page that would appear in the left navigation, the megamenu, and the mobile navigation - for example, a second level page on Cancer.gov - these are the steps to be completed:

### Drupal

- [ ] Create the site section for the new page
  - [ ] Set the page to be hidden in all navigation
- [ ] Create the page
  - [ ] Assign the site section to the page
- [ ] Publish the page
- [ ] Update the site section 
  - [ ] Assign the new page as the landing page
  - [ ] Unhide the site section
- [ ] Update the Raw HTML content block for the appropriate megamenu

- [ ] Ask the dev team to clear the cache


### Percussion 

- [ ] Update the Raw HTML content blocks for the appropriate megamenu
- [ ] Create a folder in Percussion for the required page, using the pretty URL of the page as the folder name
- [ ] Create a piece of content in that folder with the correct page title, do not assign it a pretty URL
- [ ] Publish the content
- [ ] Update the folder navon
  - [ ] Set new content as the Nav Landing Page  for the folder navon
  - [ ] Slot in the megamenu to the Megamenu HTML Slot (if page is on the top navigation)
- [ ] Republish the main navon



## Scenario - Updating a Navigation Label

If you are updating the navigation label - the text that appears in the breadcrumbs and left navigation - and that page also appears in the megamenu, these are the steps to be completed: 

### Drupal

- [ ] Update the site section navigation label
- [ ] Update the Raw HTML content block for the appropriate megamenu

- [ ] Ask the dev team to clear the cache

### Percussion 

- [ ] Update the Raw HTML content blocks for the appropriate megamenu
- [ ] Update the folder navon with the new Section Name
- [ ] Republish the main navon



## Scenario - Updating the Footer

The social icons need a different class on Percussion: span class="hidden"

### Drupal

```html
<li><a class="twitter icon no-exit-notification" href="https://twitter.com/NCIEpiTraining"><span class="show-for-sr">Twitter</span></a></li>
```

### Percussion

```html
<li><a class="twitter icon no-exit-notification" href="https://twitter.com/NCIEpiTraining"><span class="hidden">Twitter</span></a></li>
```

