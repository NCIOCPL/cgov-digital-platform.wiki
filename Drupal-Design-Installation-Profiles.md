# CancerGov Digital Platform Profile

## Configuration Management
The profile's initial configuration will be managed in modules. This configuration is used only one time - when a site is installed. Additional changes after that point are not reflected in the configuration. When modifying the configuration, the module's config/install files must be updated to reflect the change *for new sites*, AS WELL AS modify the module's install file's update hook to modify *existing sites*.

## Profile Heirarchy
There will be a main profile, cgov_site, that will be used for most (all?) sites. We will use sub-profiles when a flavor of site needs to vary in which modules are enabled. www.cancer.gov may or may not have its own profile.

## cgov_site Profile Makeup
The profile will be based on minimal, pulling in things from standard and lightning when needed. Below are the modules and configs which are required by the profile. The list should also identify what that item brings to the table.

### Required Modules
* **Core** 
  * ...
* **Contrib**
  * ...
* **cgov Specific Modules**
### Required Install Configs
* ...
  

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


