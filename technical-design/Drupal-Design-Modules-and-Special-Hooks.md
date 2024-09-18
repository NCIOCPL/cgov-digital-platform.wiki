This page covers our third-party module usage, and the reason we use them, as well as any abnormal hooks our modules implement.

## Drupal Third-Party Modules
> **Note:** All modules are current as of 8/1/2023

| Display Name | Module Name | Version | Description |
|--------------|-------------|---------|-------------|
| [Acquia Connector](https://www.drupal.org/project/acquia_connector) | acquia_connector | 4.0.8 |  |
| [Acquia Purge](https://www.drupal.org/project/acquia_purge) | acquia_purge | 8.x-1.5 | Acquia Purge is a purge plugin for clearing Varnish caches in an Acquia environment. |
| [ACSF Connector](https://www.drupal.org/project/acsf) | acsf | 8.x-2.79 | Acquia Cloud Site Factory connector is for verifying and handling updates to ACSF configuration. |
| [ACSF Duplication](https://www.drupal.org/project/acsf) | acsf_duplication | 8.x-2.79 |  |
| [ACSF Theme](https://www.drupal.org/project/acsf) | acsf_theme | 8.x-2.79 |  |
| [ACSF Variables](https://www.drupal.org/project/acsf) | acsf_variables | 8.x-2.79 |  |
| [Address](https://www.drupal.org/project/address) | address | 8.x-1.11 | The address module is used by `cgov_cancer_center` to store/display the address of the cancer centers. |
| [Admin Toolbar](https://www.drupal.org/project/admin_toolbar) | admin_toolbar | 3.5.0 | Normally the Drupal admin toolbar does not have fly-out menus, it only displays links to the top level admin pages. This module displays the entire admin menu structure as nested menus allowing editors and admins to quickly jump to the desired page. |
| [Admin Toolbar Links Access Filter](https://www.drupal.org/project/admin_toolbar) | admin_toolbar_links_access_filter | 3.5.0 | OOTB the admin toolbar displays all links regardless of the access of the user. This module removes those items the user cannot access. |
| [Admin Toolbar Search](https://www.drupal.org/project/admin_toolbar) | admin_toolbar_search | 3.5.0 |  |
| [Admin Toolbar Extra Tools](https://www.drupal.org/project/admin_toolbar) | admin_toolbar_tools | 3.5.0 |  |
| [Akamai](https://www.drupal.org/project/akamai) | akamai | 5.0.0-rc3 | This module handle <ul><li>adding Akamai cache tags to the page response header (not using the Purge module framework)</li><li>purging cache tags using a purge plugin</li><li>handling purging of urls (currently not implemented)</li></ul> |
| [Automated Logout](https://www.drupal.org/project/autologout) | autologout | 8.x-1.5 | This module automatically destroys a user session (i.e. logs them out) after a certain amount of inactivity. |
| [CKEditor 4 - LTS](https://www.drupal.org/project/ckeditor_lts) | ckeditor | 1.0.1 |  |
| [Custom Permissions](https://www.drupal.org/project/config_perms) | config_perms | 8.x-2.1 |  |
| [Configuration Update Base](https://www.drupal.org/project/config_update) | config_update | 2.0.0-alpha3 |  |
| [Crop API](https://www.drupal.org/project/crop) | crop | 8.x-2.4 | This provides the underlying framework for image cropping. It is used by the cropping tool (image_widget_crop) to allow users to set the crops for an image. It also provides an image style affect that does the actual cropping of the image. |
| [Chaos Tools](https://www.drupal.org/project/ctools) | ctools | 4.1.0 |  |
| [Embed](https://www.drupal.org/project/embed) | embed | 8.x-1.7 | This provides the underlying framework for the embedding of items into the WYSIWYG. It is a requirement of `entity_embed`. |
| [Entity Browser](https://www.drupal.org/project/entity_browser) | entity_browser | 8.x-2.10 | This provides a mechanism for a better way to find entities for an entity reference field. Almost every place a user can add related content and need to find other items in the system, entity_browser is used. This is also used by `entity_embed` to select the content for embedding. |
| [Entity Embed](https://www.drupal.org/project/entity_embed) | entity_embed | 8.x-1.6 | This module is how we allow content editors to embed the following in the WYSIWYG: <ul><li>Internal Feature Cards</li><li>Block content such as: External Feature Cards, Carousels</li><li>Images & Infographics</li><li>Videos</li></ul> |
| [Entity Reference Revisions](https://www.drupal.org/project/entity_reference_revisions) | entity_reference_revisions | 8.x-1.12 | This is the data structure that is used by the Paragraphs module. |
| [External Authentication](https://www.drupal.org/project/externalauth) | externalauth | 2.0.6 |  |
| [Features](https://www.drupal.org/project/features) | features | 5.0.0-alpha1 | This is how we package up our configurations. See [Drupal Design: Configuration Management](Drupal-Design-Configuration-Management) for more information. |
| [Features UI](https://www.drupal.org/project/features) | features_ui | 5.0.0-alpha1 |  |
| [File metadata manager](https://www.drupal.org/project/file_mdm) | file_mdm | 8.x-2.6 |  |
| [File metadata - EXIF](https://www.drupal.org/project/file_mdm) | file_mdm_exif | 8.x-2.6 |  |
| [ImageWidgetCrop](https://www.drupal.org/project/image_widget_crop) | image_widget_crop | 8.x-2.4 | This is the Field Widget that provides the UX for creating image crops. See [Media Type Images Crops](Media-Type-Images-Crops) for the crops we have defined. |
| [ImageMagick](https://www.drupal.org/project/imagemagick) | imagemagick | 8.x-3.4 | This is the image manipulation framework that replaces the problematic Drupal solution. |
| [Linkit](https://www.drupal.org/project/linkit) | linkit | 6.1.4 | This allows users to find & link to other pages of content in the CMS within the WYSIWYG. This also ensures that pages display the correct URL. |
| [Metatag](https://www.drupal.org/project/metatag) | metatag | 8.x-1.26 | The metatag module provides a framework for defining & displaying the metadata that should render on the page for the various entities. |
| [Metatag: Dublin Core](https://www.drupal.org/project/metatag) | metatag_dc | 8.x-1.26 |  |
| [Metatag: Dublin Core Advanced](https://www.drupal.org/project/metatag) | metatag_dc_advanced | 8.x-1.26 |  |
| [Metatag: Open Graph](https://www.drupal.org/project/metatag) | metatag_open_graph | 8.x-1.26 |  |
| [Metatag: Twitter Cards](https://www.drupal.org/project/metatag) | metatag_twitter_cards | 8.x-1.26 |  |
| [Moderation Sidebar](https://www.drupal.org/project/moderation_sidebar) | moderation_sidebar | 8.x-1.7 |  |
| [Paragraphs](https://www.drupal.org/project/paragraphs) | paragraphs | 8.x-1.17 |  |
| [Paragraphs Asymmetric Translation Widgets](https://www.drupal.org/project/paragraphs_asymmetric_translation_widgets) | paragraphs_asymmetric_translation_widgets | 8.x-1.3 |  |
| [Pathauto](https://www.drupal.org/project/pathauto) | pathauto | 8.x-1.13 |  |
| [Purge](https://www.drupal.org/project/purge) | purge | 8.x-3.6 |  |
| [Purge Drush](https://www.drupal.org/project/purge) | purge_drush | 8.x-3.6 |  |
| [Purge Cron Processor](https://www.drupal.org/project/purge) | purge_processor_cron | 8.x-3.6 |  |
| [Late runtime processor](https://www.drupal.org/project/purge) | purge_processor_lateruntime | 8.x-3.6 |  |
| [Core tags queuer](https://www.drupal.org/project/purge) | purge_queuer_coretags | 8.x-3.6 |  |
| [Purge UI](https://www.drupal.org/project/purge) | purge_ui | 8.x-3.6 |  |
| [Redirect](https://www.drupal.org/project/redirect) | redirect | 8.x-1.9 |  |
| [Responsive Favicons](https://www.drupal.org/project/responsive_favicons) | responsive_favicons | 2.0.1 |  |
| [SAML Authentication](https://www.drupal.org/project/samlauth) | samlauth | None |  |
| [Schema.org Metatag](https://www.drupal.org/project/schema_metatag) | schema_metatag | 8.x-2.6 |  |
| [Schema.org WebSite](https://www.drupal.org/project/schema_metatag) | schema_web_site | 8.x-2.6 |  |
| [Security Kit](https://www.drupal.org/project/seckit) | seckit | 2.0.1 |  |
| [PHP Authentication shield](https://www.drupal.org/project/shield) | shield | 8.x-1.8 |  |
| [Simple XML Sitemap](https://www.drupal.org/project/simple_sitemap) | simple_sitemap | 4.1.9 |  |
| [Sophron](https://www.drupal.org/project/sophron) | sophron | 2.1.0 |  |
| [Token](https://www.drupal.org/project/token) | token | 8.x-1.15 |  |
| [Token Filter](https://www.drupal.org/project/token_filter) | token_filter | 2.2.1 | This is used to fulfill a requirement for the Public Reuse Notice that appears at the bottom of content pages. The contents of the notice should be editable in the CMS (as a `block_content` entity), but also display the title of the current page in the attribution directions. This module allows us to reference any Drupal token within the content, and upon rendering it is displayed. |
| [Twig Field Value](https://www.drupal.org/project/twig_field_value) | twig_field_value | 2.0.2 |  |
| [Twig Tweak](https://www.drupal.org/project/twig_tweak) | twig_tweak | 3.3.0 |  |
| [Views Reference Field](https://www.drupal.org/project/viewsreference) | viewsreference | 8.x-2.0-beta6 | This allows us to use a view in an Entity Reference Field. We use it to make the `cgov_dynamic_list` paragraph that features blog posts and press releases on various Landing & Mini-landing pages. |
| [Yaml Content](https://www.drupal.org/project/yaml_content) | yaml_content | 8.x-1.0-alpha9 | This is the key module that allows us to load in the sample content we use locally and on ACE environments. |


## Special Hooks