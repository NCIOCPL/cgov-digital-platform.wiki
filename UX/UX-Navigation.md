# Overview

The [Site Sections Vocabulary](Vocabularies-Site-Sections) defines the structure of the web site. It drives the UX for:
* Breadcrumb
* Section Navigation (left bar on desktop, "tongue" on mobile)
* The Main Navigation 
  * including what to display in the mega menu pane, which is just free-form HTML
* The Mobile Navigation

There are some common rules for displaying these elements, and of course, more specific rules for each type.

# Data Model Cliff Notes
.


# Common Rules/Information

* As a general rule the navigation structures are contextually displayed based on the page you are viewing. This ranges from highlighting an element in the nav, to choosing the correct section nav to display.
* If a section does not have a landing page the section nav and breadcrumb does **not** display
  * Breadcrumb exception: you also stop drawing that branch of the tree
* Breadcrumbs can display an unlimited number of breadcrumbs (with the exception of rule above)
