When a content change necessitates a change to navigation, there are multiple steps that need to be taken to make sure that everything appears correctly.

- [What Drives Navigation](#what-drives-navigation)
- [Formatting Issues](#formatting-issues)
- [Pro Tips](#pro-tips)
- [Scenario - Adding a Page](#scenario---adding-a-page)
- [Scenario - Updating a Navigation Label](#scenario---updating-a-navigation-label)
- [Scenario - Updating the Footer](#scenario---updating-the-footer)


## What Drives Navigation

There are several areas of navigation that are driven by different systems.

### Websites

Cancer.gov and the microsites web content get their navigation from within Drupal.

- Desktop left navigation and breadcrumbs - Drupal site sections
- Desktop mega menus - Drupal block library
- Mobile menu - Drupal site sections

### App modules

App modules like Search and Resources for Researchers are still pulling from Percussion. 

- Desktop left navigation and breadcrumbs - n/a
- Desktop mega menus - Percussion HTML blocks
- Mobile menu - Percussion folder structure/navons
  

Note that mobile navigation on microsites only shows the very top level.

#### DCEG and Percussion
In general, sites have maintained their original folder structure. DCEG is an exception. All of DCEG app module navigation - desktop and mobile - is run by a single block of HTML in a cancer.gov file.

​	CancerGov / dceg-search-results




## Formatting Issues

Certain formatting issues can affect the appearance and. function of navigation. 

### HTML or XML

Percussion megamenus need to be valid XML, while Drupal only requires valid HTML. 

- Self-closing tags need the `/>` . (`<br/>`)
- Tags with “optional” endings ( `<p>`) actually do need the closing tag.
- Ampersands must be written as `&amp;` , less than (<) must be written as `&lt;`, and greater than (>) must be written as `&gt;`.
- Use the unicode characters, not html. (e.g. ™ instead of `&trade;`)

There are tools to test the validity of XML: https://www.xmlvalidation.com/

### Minimizing

In Drupal, sometimes the column formatting of megamenus will not work if the HTML doesn't have all whitespace removed. (We don't know why.)

When you minimize, be careful about how much your tool strips out - some minimizers will remove "" around classes and other things that the HTML still needs to work correctly. Many will also strip the closing tags needed for valid XML. 

**A simple compressor:** https://www.textfixer.com/html/compress-html-compression.php

If that doesn't work, try: 

**A more complex minimizer:** https://kangax.github.io/html-minifier/ 

Suggest unchecking all defaults and just using "Collapse whitespace". NOTE that this will strip out self-closing tags, meaning that it is NOT valid for Percussion. You will need to find/replace to put the `<br />` back in


### Hiding the exit notification

If you are editing the footer, the social media icons require different span classes to be added.

- Drupal: `<span class="show-for-sr">`
- Percussion: `<span class="hidden">`



## Pro Tips

* Make sure you get a clean copy of the CURRENT code blocks before you start updating. Percussion and Drupal both are finicky about specifics in HTML formatting, and one error may cause the menu to become invisible. 
* For Drupal changes, test any changes on a dev site first. For Percussion, some sites don't have dev options, so check on `preview.cancer.gov` before publishing.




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



**If the page would also appear in mobile navigation**

*This is only applicable to cancer.gov pages and top-level navigation for the microsites*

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
