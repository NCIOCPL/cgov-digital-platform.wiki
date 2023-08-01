This page covers our third-party module usage, and the reason we use them, as well as any abnormal hooks our modules implement.

## Drupal Modules
> **Note:** All modules are current as of 8/1/2023

### Acquia Connector (acquia_connector) 
* **Machine Name:** acquia_connector 
* **Version:** 4.0.3 

### Acquia Purge (acquia_purge) 
* **Machine Name:** acquia_purge 
* **Version:** 8.x-1.1 

Acquia Purge is a purge plugin for clearing Varnish caches in an Acquia environment.

### ACSF Connector (acsf) 
* **Machine Name:** acsf 
* **Version:** 8.x-2.73

Acquia Cloud Site Factory connector is for verifying and handling updates to ACSF configuration.

### ACSF Duplication (acsf_duplication) 
* **Machine Name:** acsf_duplication 
* **Version:** 8.x-2.73 
 

### ACSF Theme (acsf_theme) 
* **Machine Name:** acsf_theme 
* **Version:** 8.x-2.73 
 

### ACSF Variables (acsf_variables) 
* **Machine Name:** acsf_variables 
* **Version:** 8.x-2.73 
 

### Address (address) 
* **Machine Name:** address 
* **Version:** 8.x-1.11 

The address module is used by `cgov_cancer_center` to store/display the address of the cancer centers.

### Admin Toolbar (admin_toolbar) 
* **Machine Name:** admin_toolbar 
* **Version:** 3.0.3 

Normally the Drupal admin toolbar does not have fly-out menus, it only displays links to the top level admin pages. This module displays the entire admin menu structure as nested menus allowing editors and admins to quickly jump to the desired page.

### Admin Toolbar Links Access Filter (admin_toolbar_links_access_filter) 
* **Machine Name:** admin_toolbar_links_access_filter 
* **Version:** 3.0.3 
 
OOTB the admin toolbar displays all links regardless of the access of the user. This module removes those items the user cannot access.

### Admin Toolbar Search (admin_toolbar_search) 
* **Machine Name:** admin_toolbar_search 
* **Version:** 3.0.3 
 

### Admin Toolbar Extra Tools (admin_toolbar_tools) 
* **Machine Name:** admin_toolbar_tools 
* **Version:** 3.0.3 
 

### Akamai (akamai) 
* **Machine Name:** akamai 
* **Version:** None 

This module handles:
* adding Akamai cache tags to the page response header (not using the Purge module framework)
* purging cache tags using a purge plugin
* handling purging of urls (currently not implemented)

### Automated Logout (autologout) 
* **Machine Name:** autologout 
* **Version:** 8.x-1.4 

This module automatically destroys a user session (i.e. logs them out) after a certain amount of inactivity. 

### Custom Permissions (config_perms) 
* **Machine Name:** config_perms 
* **Version:** 8.x-2.0 


### Configuration Update Base (config_update) 
* **Machine Name:** config_update 
* **Version:** 8.x-1.7 
 

### Crop API (crop) 
* **Machine Name:** crop 
* **Version:** 8.x-2.1 

This provides the underlying framework for image cropping. It is used by the cropping tool (image_widget_crop) to allow users to set the crops for an image. It also provides an image style affect that does the actual cropping of the image.

### Chaos Tools (ctools) 
* **Machine Name:** ctools 
* **Version:** 8.x-3.7 


### Embed (embed) 
* **Machine Name:** embed 
* **Version:** 8.x-1.6 

This provides the underlying framework for the embedding of items into the WYSIWYG. It is a requirement of `entity_embed`. 

### Entity Browser (entity_browser) 
* **Machine Name:** entity_browser 
* **Version:** 8.x-2.8 

This provides a mechanism for a better way to find entities for an entity reference field. Almost every place a user can add related content and need to find other items in the system, entity_browser is used. This is also used by `entity_embed` to select the content for embedding. 

### Entity Embed (entity_embed) 
* **Machine Name:** entity_embed 
* **Version:** 8.x-1.2 

This module is how we allow content editors to embed the following in the WYSIWYG:
* Internal Feature Cards
* Block content such as: External Feature Cards, Carousels, 
* Images & Infographics 
* Videos

### Entity Reference Revisions (entity_reference_revisions) 
* **Machine Name:** entity_reference_revisions 
* **Version:** 8.x-1.10 

This is the data structure that is used by the Paragraphs module.

### External Authentication (externalauth) 
* **Machine Name:** externalauth 
* **Version:** 8.x-1.4 
 

### Features (features) 
* **Machine Name:** features 
* **Version:** 8.x-3.12 

This is how we package up our configurations. See [Drupal Design: Configuration Management](Drupal-Design-Configuration-Management) for more information.

### Features UI (features_ui) 
* **Machine Name:** features_ui 
* **Version:** 8.x-3.12 


### File metadata manager (file_mdm) 
* **Machine Name:** file_mdm 
* **Version:** 8.x-2.1 
 

### File metadata - EXIF (file_mdm_exif) 
* **Machine Name:** file_mdm_exif 
* **Version:** 8.x-2.1 
 

### ImageWidgetCrop (image_widget_crop) 
* **Machine Name:** image_widget_crop 
* **Version:** 8.x-2.3 

This is the Field Widget that provides the UX for creating image crops. See [Media Type Images Crops](Media-Type-Images-Crops) for the crops we have defined.

### ImageMagick (imagemagick) 
* **Machine Name:** imagemagick 
* **Version:** 8.x-3.2 

This is the image manipulation framework that replaces the problematic Drupal solution.

### Linkit (linkit) 
* **Machine Name:** linkit 
* **Version:** 8.x-5.0-beta13 

This allows users to find & link to other pages of content in the CMS within the WYSIWYG. This also ensures that pages display the correct URL.

### Metatag (metatag) 
* **Machine Name:** metatag 
* **Version:** 8.x-1.16 

The metatag module provides a framework for defining & displaying the metadata that should render on the page for the various entities.

### Metatag: Dublin Core (metatag_dc) 
* **Machine Name:** metatag_dc 
* **Version:** 8.x-1.16 
 

### Metatag: Dublin Core Advanced (metatag_dc_advanced) 
* **Machine Name:** metatag_dc_advanced 
* **Version:** 8.x-1.16 
 

### Metatag: Open Graph (metatag_open_graph) 
* **Machine Name:** metatag_open_graph 
* **Version:** 8.x-1.16 
 

### Metatag: Twitter Cards (metatag_twitter_cards) 
* **Machine Name:** metatag_twitter_cards 
* **Version:** 8.x-1.16 
 

### Moderation Sidebar (moderation_sidebar) 
* **Machine Name:** moderation_sidebar 
* **Version:** 8.x-1.4 
 

### Page Manager (page_manager) 
* **Machine Name:** page_manager 
* **Version:** 8.x-4.0-beta6 
 

### Page Manager UI (page_manager_ui) 
* **Machine Name:** page_manager_ui 
* **Version:** 8.x-4.0-beta6 
 

### Panels (panels) 
* **Machine Name:** panels 
* **Version:** 8.x-4.6 
 

### Paragraphs (paragraphs) 
* **Machine Name:** paragraphs 
* **Version:** 8.x-1.15 
 

### Paragraphs Asymmetric Translation Widgets (paragraphs_asymmetric_translation_widgets) 
* **Machine Name:** paragraphs_asymmetric_translation_widgets 
* **Version:** 8.x-1.2 
 

### Pathauto (pathauto) 
* **Machine Name:** pathauto 
* **Version:** 8.x-1.8 
 

### Purge (purge) 
* **Machine Name:** purge 
* **Version:** 8.x-3.0 
 

### Purge Drush (purge_drush) 
* **Machine Name:** purge_drush 
* **Version:** 8.x-3.0 
 

### Cron processor (purge_processor_cron) 
* **Machine Name:** purge_processor_cron 
* **Version:** 8.x-3.0 
 

### Late runtime processor (purge_processor_lateruntime) 
* **Machine Name:** purge_processor_lateruntime 
* **Version:** 8.x-3.0 
 

### Core tags queuer (purge_queuer_coretags) 
* **Machine Name:** purge_queuer_coretags 
* **Version:** 8.x-3.0 
 

### Purge UI (purge_ui) 
* **Machine Name:** purge_ui 
* **Version:** 8.x-3.0 
 

### Redirect (redirect) 
* **Machine Name:** redirect 
* **Version:** 8.x-1.6 
 

### Role Delegation (role_delegation) 
* **Machine Name:** role_delegation 
* **Version:** 8.x-1.1 
 

### Security Kit (seckit) 
* **Machine Name:** seckit 
* **Version:** 2.0.0 
 

### PHP Authentication shield (shield) 
* **Machine Name:** shield 
* **Version:** 8.x-1.4 
 

### Simple XML Sitemap (simple_sitemap) 
* **Machine Name:** simple_sitemap 
* **Version:** 8.x-3.10 
 

### SimpleSAMLphp Authentication (simplesamlphp_auth) 
* **Machine Name:** simplesamlphp_auth 
* **Version:** 8.x-3.2 
 

### Sophron (sophron) 
* **Machine Name:** sophron 
* **Version:** 8.x-1.1 
 

### Token (token) 
* **Machine Name:** token 
* **Version:** 8.x-1.9 
 

### Token Filter (token_filter) 
* **Machine Name:** token_filter 
* **Version:** 8.x-1.3 

This is used to fulfill a requirement for the Public Reuse Notice that appears at the bottom of content pages. The contents of the notice should be editable in the CMS (as a `block_content` entity), but also display the title of the current page in the attribution directions. This module allows us to reference any Drupal token within the content, and upon rendering it is displayed.

### Twig Field Value (twig_field_value) 
* **Machine Name:** twig_field_value 
* **Version:** 2.0.0 
 

### Twig Tweak (twig_tweak) 
* **Machine Name:** twig_tweak 
* **Version:** 3.2.0 
 

### Views Reference Field (viewsreference) 
* **Machine Name:** viewsreference 
* **Version:** 8.x-2.0-beta2 
This allows us to use a view in an Entity Reference Field. We use it to make the `cgov_dynamic_list` paragraph that features blog posts and press releases on various Landing & Mini-landing pages.

### Yaml Content (yaml_content) 
* **Machine Name:** yaml_content 
* **Version:** 8.x-1.0-alpha7 
This is the key module that allows us to load in the sample content we use locally and on ACE environments. 


## Special Hooks