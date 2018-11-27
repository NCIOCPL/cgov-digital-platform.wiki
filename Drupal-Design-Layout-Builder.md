## Module Summary
Layout Builder is the new experimental module in Drupal core which provides an alternate way to customize and configure layouts. 

At its core Layout Builder allows users to customize the display modes of rendered entities by placing fields and blocks in regions.

Compare this to the Field Layout module which allows users to configure the display and form display by arranging fields in columns.

Layout Builder currently is built upon the Drupal 8 Layout API. Before the Layout APIs integration's into core,   modules would register themselves using the API module (Layout Pugin)[https://www.drupal.org/project/layout_plugin] https://www.drupal.org/node/2578731

With the addition of Layout Builder and the Layout API to core, comes an additional Layout Discovery module, which allows modules or themes to register layouts, and for other modules to list the available layouts and render them.

Layout Plugin is therefore no longer the recommended approach and, due to conflicts, Layout Plugin and Layout Discovery cannot both be enabled at the same time. 


Layout API
https://www.drupal.org/docs/8/api/layout-api

##Underlying Implementation

### Layout Registration

### Storage

##Known Issues
### Translations

### Revisions


## Required Patches for CGOV Implementation

## CGOV Implementation Strategy

