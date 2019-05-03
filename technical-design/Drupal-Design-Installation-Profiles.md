# CancerGov Digital Platform Profile
In the past when a Drupal site was developed, one would perform the initial installation, develop modules and configuration, push the code to production and then build the site content. Past the initial install, the profile was never used again. With the Acquia Cloud Pipelines CI/CD process, the profile is used for each build. High level process – composer install, site is installed from scratch (drush si) and BeHat tests are run against that instance; the resulting built artifacts are pushed to the artifact server, ready for deployment.

Additionally, Acquia Cloud Site Factory uses installation profiles when creating new sites. Spinning up a microsite will use the install profile to create the site. This will also allow us in the future to create different flavors of microsites.

## Approach
We will build our own profile based on vanilla Drupal core distribution, using Lightning as a reference. The reason is that while Lightning is very attractive, the update cycle does not align with this project and our proposed approach. We should use it as a reference in how it has built out a good editorial experience, but align to the Drupal core modules instead of deprecated third-party modules. (e.g. Panels) It should also be noted that the example, Panels, also does not support our requirements for workflow and translatability of content.

## [Configuration Management](Drupal-Design-Configuration-Management)
The profile's initial configuration will be managed in modules. This configuration is used only one time - when a site is installed. Additional changes after that point are not reflected in the configuration. When modifying the configuration, the module's config/install files must be updated to reflect the change *for new sites*, AS WELL AS modify the module's install file's update hook to modify *existing sites*.

## Profile Heirarchy
There will be a main profile, cgov_site, that will be used for most (all?) sites. We will use sub-profiles when a flavor of site needs to vary in which modules are enabled. www.cancer.gov may or may not have its own profile.

## cgov_site Profile Makeup
The profile will be based on minimal, pulling in things from standard and lightning when needed. Below are the modules and configs which are required by the profile. The list should also identify what that item brings to the table.

### Required Core and Contrib Modules
| Module        | Source        | Profile Source | Purpose  |
| ------------- | ------------- | -----------| -------- |
| node  | core  | minimal | basis for all content pages |
| block  | core  | minimal  | basis for all blocks |
| dblog  | core  | minimal  |  |
| page_cache  | core  | minimal  | page caching for anonymous users |
| dynamic_page_cache  | core  | minimal | page caching for authenticated users |
| toolbar | core | standard | menu bar at top (replace with contrib Admin_Toolbar) |
| config | core | standard | manage config settings |
| taxonomy | core | standard |  |
| views_ui | core | standard |  |
| field_ui | core | standard |  |
| user | core | standard | manage users |
| path | core | standard | path aliases |
| datetime | core | standard | Field Type for dates |
| datetime_range | core | standard | Field Type for date ranges |
| file | core | standard | Field Type for binary files |
| image | core | standard | Field Type for image files |
| link | core | standard | Field Type for url/title links |
| options | core | standard | Field Type for <select> |
| text | core | standard | Field Type for text fields |
| media | core | - | Support Media entity (file, video, remote video, image) |
| workflow | core | - | Allow approval workflows to be defined |
| language | core | - | Allow multilingual content |
| content_translation | core | - | Manage multilingual content |
| content_moderation | core | - | Allow moderation approvals withing workflows |
| admin_toolbar | contrib | - | add toolbar dropdowns |
| admin_toolbar_tools | contrib | - | add more toolbar functionality |


### Custom Modules
A modules should follow the Drupal standards for a folder structure. When Parent Module is listed in the table below, then that child module will be placed in the parent module's `<parent>/modules` directory. **Content types should be broken out into their own modules to allow for easier configuration management.** If a content type will be used on every site, then its parent should be cgov_core.

| Module      | Parent Module | Description  |
| ----------- | ------------- | ------------ |
| cgov_core | | Core module containing shared configuration (fields, workflow, display modes, etc) |
| cgov_article | cgov_core | Article Content Type |
| cgov_home_landing | cgov_core | Home and Landing Page Content Types |
| cgov_blogs | TBD | This contains blog posts & series and all the functionality around them |
| cgov_factsheet | TBD | This contains the factsheet, it is also TBD depending on requirements and if it can merge with article. **NOTE:** This may be cgov only, or it may go into core. |
| cgov_infographic | TBD | Infographic |
| cgov_events | TBD | event content types, and whatever they may need |
| cgov_biography | TBD | biography content type |
| cgov_supporting_media | TBD | The platform's supporting items like Video Playlists & Image Carousels |
| cgov_application_module | TBD | Base constructs for building App modules. |
| cgov_form | TBD | Content forms for building contact us pages |
| pdq_core | cgov_core | Provides shared configuration (fields, workflow, etc) for PDQ Content types |
| pdq_cancer_information_summary | | [PDQ Cancer Information Summary](Content-Type-PDQ-Cancer-Information-Summary) content type |
| pdq_drug_information_summary | | [PDQ Drug Information Summary](Content-Type-PDQ-Drug-Info-Summary) content type |

### Required Themes
* seven (admin)

### Custom Themes
| Theme       | Description |
| ----------- | ----------- |
| cgov_common | see [Themes Design](Drupal-Design-Themes) for more information |
| cgov_admin  | Based on Seven, with no real changes. Allows us to name block configuration and install admin theme settings |


## File Structure
### Guidelines for platform-wide modules
* All modules and themes should be preceeded with `cgov_` this allows us to find and enable those items easily.
* All modules should have a `package` name of `CGov Digital Platform`

### Structure
The following folder will reside under docroot/profiles/custom
* cgov_site - The main profile which will be installed on most sites, and the profile which other sites will inherit. This should be based on minimal, with some bits from standard and lightning...
  * config/install - Where any config files that cannot be packaged as module configs go
  * modules - Where the modules go, see [custom modules](#Custom-Modules) above.
  * themes - Where the core themes go, see [custom themes](#Custom-Themes) above.

## Alternate Approaches Evaluated
* **Use Lightning**
  * BLOCKER - Lighting lags behind Drupal core, for example, it still uses Panelizer instead of Layout Builder, which the Lightning Layout module still being in a beta/alpha state.
  * Lightning comes with a number of opinions, some of which we do not agree with. Primarily the use of Panels and Panelizer for Landing Pages. In the PoC, we could not remove Panelizer without breaking the Acquia Pipeline process.
  * Lighting is the Acquia supported distribution, which means that alpha and beta modules fall under their security teams support. (as opposed to the Drupal security teams stance of not checking alpha and beta modules)
  * Lightning also has a number of implementations for providing a better editorial experience based on customer feedback.
* **Create a Lightning Sub-profile**
  * Could disable core items, but the core requires a number of additional modules we would not want
  * This was a possible route, however, we would still have update cycle lag
* Create a Profile using Lightning Modules
  * Lightning Modules require Lightning Core, which forces patches on top of the Drupal core; if we need a different core, then we would encounter trouble.
* Use a minimal profile and just use <root>/config configuration to manage what is installed
  * This is like creating our own, except it would not support Site Factory well.
  * There is no reason not to create our own profile at that point

## ADDITIONAL NOTES
### Possible Contrib modules that could be used? Not loaded yet.
Remove from list as they are added above
- admin_toolbar, admin_toolbar_extras
- permissions_filter - improve User->Permissions admin page
- module_filter - improve Modules admin page
- ctools
- token
- pathauto
- libraries_api
- metatag - manage per-page metadata`
- Paragraphs
- Entity Reference Revisions - Used by Paragraphs
- Field Group - Allow tabs, vertical tabs, fieldsets, etc. in nodes
- Devel - Dev Tools
- Google Analytics - Stats
- Google Tag Manager - Allow JS configurable JS injection
- Redirect -
- Search API / Facets / Search API Solr Search - Faceted Search
- Simple XML Sitemap
- Honeypot - form bot protection
- Linkit - Better link finder
- Better Exposed Filters - Makes Views Happier
- Address - Field type for address(es)
- Mail System / SMTP / Swift Mailer / etc - Email sending tools
- Reroute Email - Prevent emails from being accidentally sent on non-prod installs
- Backup and Migrate - Backup site content and files
- Content Moderation - Allow workflows
- Content Moderation Revisions / workbench_email - send email on transitions
- Notify - let users subscribe to page updates (or use GovDelivery)
- Views Infinite Scroll - useful on (esp) mobile devices instead of paging
- Display Suite - Better node layout controls
- Computed Field - If needed
- Focal Point - Image cropping by point
- Block Class - add classes to blocks
- Menu Class - add classes to menu items
- Menu Link Attributes - Tweak menu items and their wrappers
- EU Cookie Compliance / GDBR - EU Compliance
- Config Split - manage per-server/site/other configuration variations
- Views Reference Field - Add views to Paragraphs
- Diff - show revision changes
- Easy Breadcrumb - Allow breadcrumb overrides
- Smart Trip - better snippet trimming
- Link Attributes Widget - per-link styling
- Media - Image/video management (lift from Lightning?)
- Ultimate Cron - better scheduled jobs management
- Twig Tweak / Twig Field Value - Handy Twig functions
- Scheduler - Publish/unpublish nodes by datetime
- Security Kit - Harden site
- Paranoia - Harden site
- Image Effect - better image styling options

### Required Install Configs
- system.action.user_add_role_action.administrator.yml
- system.action.user_remove_role_action.administrator.yml
- system.theme.global.yml
- system.theme.yml
- user.role.administrator.yml
- user.settings.yml
