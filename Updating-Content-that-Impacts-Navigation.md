When a content change necessitates a change to navigation, there are multiple steps that need to be taken to make sure that everything appears correctly.

- [What Drives Navigation](#what-drives-navigation)
- [Mega Menu - Formatting Issues](#mega-menu-formatting-issues)
- [Scenario - Adding a Page](#scenario---adding-a-page)
- [Scenario - Updating a Navigation Label](#scenario---updating-a-navigation-label)


## What Drives Navigation

Navigation is split in two systems:

1. Site sections drive the left navigation, breadcrumbs, and mobile navigation.
1. Drupal blocks of raw HTML create the desktop megamenus.


## Mega Menu - Formatting Issues

Certain formatting issues can affect the appearance and function of navigation. 

### Minimizing

In Drupal, sometimes the column formatting of megamenus will not work if the HTML doesn't have all whitespace removed. (We don't know why.)

When you minimize, be careful about how much your tool strips out - some minimizers will remove "" around classes and other things that the HTML still needs to work correctly. Many will also strip the closing tags needed for valid XML. 

**A simple compressor:** https://www.textfixer.com/html/compress-html-compression.php

If that doesn't work, try: 

**A more complex minimizer:** https://kangax.github.io/html-minifier/ 

Suggest unchecking all defaults and just using "Collapse whitespace". NOTE that this will strip out self-closing tags, meaning that it is NOT valid for Percussion. You will need to find/replace to put the `<br />` back in


### Hiding the exit notification

If you are editing the footer, the social media icons require different span classes to be added to hide the exit notification.

```html
<li><a class="twitter icon no-exit-notification" href="https://twitter.com/NCIEpiTraining"><span class="show-for-sr">Twitter</span></a></li>
```



### Pro Tips

* Make sure you get a clean copy of the CURRENT code blocks before you start updating. Drupal can be finicky about specifics in HTML formatting, and one error may cause the menu to become invisible. 
* Test any changes on DEV first. 




## Scenario - Adding a Page

To add a page that adding a page that would appear in navigation, these are the steps to be completed:

- [ ] Create the site section for the new page
  - [ ] The site section won't show until there is a landing page attached to it - but you can also hide it by checking the "hide" boxes
- [ ] Create the page
  - [ ] Assign the site section to the page
- [ ] Publish the page
- [ ] Update the site section 
  - [ ] Assign the new page as the landing page
  - [ ] Unhide the site section (if necessary)


If the page also appears in the megamenu:
- [ ] Update the Raw HTML content block for the appropriate megamenu 
- [ ] Clear the cache by going to Configuration > Search and Metadata > Invalidate main nav from cache. NOTE: This should be done in the evening (8PM ET or later) to avoid slowing down the site during heavy use hours.


## Scenario - Updating a Navigation Label

If you are updating the navigation label - the text that appears in the breadcrumbs and left navigation - and that page also appears in the megamenu, these are the steps to be completed: 

- [ ] Update the site section navigation label
- [ ] Update the Raw HTML content block for the appropriate megamenu
- [ ] Clear the main nav cache 



