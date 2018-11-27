# CancerGov Digital Platform Profile

## Configuration Management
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
| options | core | standard | Field Type for **???** |
| text | core | standard | Field Type for **text???** |

### Custom Modules
| Module      | Parent Module | Description  |
| ----------- | ------------- | ------------ |
| cgov_core | | Core module containing shared configuration (fields, workflow, etc) |
| cgov_article | cgov_core | Article Content Type |
| cgov_home_landing | cgov_core | Home and Landing Page Content Types |



#### from Contrib (possible candidates only at this point)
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
-

### Required Themes
 - cgov_common (front-end)
 - seven (admin)

### Required Install Configs
- system.action.user_add_role_action.administrator.yml
- system.action.user_remove_role_action.administrator.yml
- system.theme.global.yml
- system.theme.yml
- user.role.administrator.yml
- user.settings.yml

## File Structure
### Guidelines for platform-wide modules
* All modules and themes should be preceeded with `cgov_` this allows us to find and enable those items easily.
* All modules should have a `package` name of `CGov Digital Platform`

### Structure
The following folder will reside under docroot/profiles/custom
* cgov_site - The main profile which will be installed on most sites, and the profile which other sites will inherit. This should be based on minimal, with some bits from standard and lightning...
  * config/install - Where any config files that cannot be packaged as module configs go
  * modules - Where the modules go
    * cgov_core - The platform's core module containing the common fields, entities, and configuration such as display modes. If something needs to be available to ALL sites, it goes here. Entities include:
      * Home Content Type
      * Landing Page Content Type
      * Article CT
      * General CT
      * Topic Page CT
      * Image Media
      * Video Media
      * Document Media
      * Layout support, Dynamic List support
    * cgov_blogs - This contains blog posts & series and all the functionality around them
    * cgov_factsheet - This contains the factsheet. **NOTE:** This may be cgov only, or it may go into core.
    * cgov_infographic - Infographic
    * cgov_events - event content types, and whatever they may need
    * cgov_biography - biography content type
    * cgov_supporting_media - The platform's supporting items like Video Playlists & Image Carousels
    * cgov_application_module - Base constructs for building App modules.
    * cgov_form - Content forms for building contact us pages
  * themes - Where the core themes go.
    * cgov_common - see [Themes Design](Drupal-Design-Themes) for more information
  *


