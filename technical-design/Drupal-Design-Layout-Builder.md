```diff
- This page is out of date. We did not use layout builder as it was not ready.
```

# CGOV Layout Objectives and Criteria
* The system shall provide a mechanism for creating flexible layouts for pages
* Content creators should be able to choose from a curated set of content types and blocks
* Custom layouts should be translatable, with each version able to render a different look and feel
* Layout modifications should move through the workflow
   * Modifications of layouts should ideally be tied to the revision 
* The ability to create ad-hoc layouts for specific nodes
* The ability to restrict the types of content available for placement within the layout "slots"

# Layout Builder
## Module Summary
Layout Builder is the new experimental module in Drupal core which provides an alternate way to customize and configure layouts. 

At its core Layout Builder allows users to customize the display modes of rendered entities by placing fields and blocks in regions.

Compare this to the Field Layout module which allows users to configure the display and form display by arranging fields in columns.

Layout Builder takes control over the rendering of an entity view mode. Normally in Drupal, a view mode is just a list of fields you want to display, and in which order. These simplistic lists of fields are usually passed to a theme template responsible for taking the raw field data and rendering it into the designed page.

With Layout Builder, a view mode consists of multiple "sections" that can contain multiple "blocks." A "Section" references a specific "Layout" (2 column, 3 column, etc). Each field of the entity can be displayed via a new field_block.

### Layout API
Layout Builder currently is built upon the Drupal 8 Layout API. Before the Layout APIs integration's into core,   modules would register themselves using the API module [Layout Pugin](https://www.drupal.org/project/layout_plugin) https://www.drupal.org/node/2578731

With the addition of Layout Builder and the Layout API to core, comes an additional **Layout Discovery** module, which allows all modules or themes to register layouts, and for other modules to list the available layouts and render them. It includes a 'base hook' that allows template_preprocess_layout() to run for all layouts.

Layout Plugin is therefore no longer the recommended approach and, due to conflicts, Layout Plugin and Layout Discovery cannot both be enabled at the same time. 

### Contrib Modules
As per Drupal 8 community Standards, the Layout Builder module aims to provide core functionality, leaving other customization to contrib modules. 

Modules to note include the following:
[Layout Library](https://www.drupal.org/project/layout_library)
The layout library module aims to demonstrate core functions applied to Layout Builder in order to achieve greater customization than provided by the core module.

* Site builders can create and deploy pre-defined layouts for each entity-type and bundle combination.
* Content editors can pick from existing layouts.
* Site admins can prevent content-editors from creating their own bespoke layouts but give them the ability to customize layouts on a per-content-item basis.

(Layout Builder Restrictions)[https://www.drupal.org/project/layout_builder_restrictions]
Out of the box all blocks/layouts are displayed. There is an add on module with some movement behind it which allows you to restrict blocks and layouts for entities or groups of entities.

It uses ‘hook_plugin_filter_TYPE__CONSUMER_alter()’  which as of 8.6 is the preferred core Drupal way of filtering plugins at runtime.

[Layout Discover Override](https://www.drupal.org/project/layout_discovery_override)
By default the Layout Discovery Module ships with default layouts that cannot be disabled. This module demonstrates one approach to limiting the layouts available to content authors.

The Layout Discovery Override module achieves this by altering the core LayoutPluginManager class and modifies it to skip the layouts found in the Layout Discovery modules directory.

### Reference Links
Layout API
https://www.drupal.org/docs/8/api/layout-api

## Underlying Implementation

### Layout Classes
Under the hood layouts are plugins that implement the LayoutInterface. By default, any layouts that don't specify a 'class' key in their configuration use the default layout class (\Drupal\Core\Layout\LayoutDefault).

The LayoutDefault class doesn't actually do anything special beside generating the build array containing the attached libraries, layout, and templates defined in your layout config and verifying the regions defined in the layout actually exist. 

The build array is an associative array keyed by region name, containing render arrays representing the content that should be placed in each region.

It is possible to create a custom 'class' for a layout to attach additional settings however it worth nothing the following:

While you can specify a custom 'class' with layouts registered in both modules and themes,the class itself **MUST be in a module**. Themes can't contain autoloadable class files.

### Storage
Currently there appear to be two storage strategies:

The default layout for a content type is stored in the third_party_settings for the specific view mode configuration. 

For node-specific layout overrides, the overriding list of blocks in the section are stored within a layout_builder__layout field added to the content entity.

The Layout Builder architecture theoretically works with any entity type that supports Section Storage. Specifically, any entity that is "fieldable" is supported.

Additional storage options should be feasible pending the following ticket: https://www.drupal.org/project/drupal/issues/2976148

Reference: https://www.phase2technology.com/blog/creating-mega-menu-layout-builder

## Layout Registration

### Layout Definition Keys

Each layout definition must have the following keys:

**label**
    The human-readable name of the layout.

**category**
    The human-readable category to which the layout belongs.

**regions**
    Array of regions in the layout. The keys are the regions' machine names and the
    values are sub-arrays containing the following elements:
   * **label:(required)** The human-readable name of the region.

**theme**
    If specified, the theme hook which will be used to render this layout. It's
    expected that the module or theme which registers the layout will also register this
    theme hook. If you use this key, you cannot use template.

**template**
    If specified, the template to use to render the layout, relative to the given
    path, without the .html.twig extension. If given, the template will be
    automagically registered with the theme system. If you use this key, you cannot use
    theme. 

Each layout definition can also have the following optional keys:

**default_region**
    Machine-readable name of the default region.
**icon_map**
    YML structure to describe the icon used in the layout builder interface

i.e
```
   * @param string[][] $icon_map
   *   A two-dimensional array representing the visual output of the layout.
   *   For the following shape:
   *   |------------------------------|
   *   |                              |
   *   |             100%             |
   *   |                              |
   *   |-------|--------------|-------|
   *   |       |              |       |
   *   |       |      50%     |  25%  |
   *   |       |              |       |
   *   |  25%  |--------------|-------|
   *   |       |                      |
   *   |       |         75%          |
   *   |       |                      |
   *   |------------------------------|
   *   The corresponding array would be:
   *   - ['top']
   *   - ['first', 'second', 'second', 'third']
   *   - ['first', 'bottom', 'bottom', 'bottom'].

```
**description**
    Optional description of the layout.
**path**
    Path (relative to the module or theme) to resources like icon or template.
**library**
    The asset library to load for this layout. If given, it's expected that the module
    or theme which registers the layout has also registered the library in its
    *.libraries.yml file. If you use this key, you cannot use the css key.

## Registration Alternatives

### *layouts.yml file
The simplest way to register a layout definition is to create a *.layouts.yml for the module or theme which gets automatically registered by Drupal. The layout specifies a twig template which which outputs the content of each region.

If you are using the same template to render multiple layouts templates can selected using hook theme in the module or theme. For example  After registering the .layouts.yml file use the machine name for the hook instead of the template name.

### PHP Class with Annotations
If you have a one-off layout that uses a custom class, it can be easier register it in PHP with annotations
To do this, you put a @Layout annotation above the layout class using the same keys as in the *.layouts.yml. 

For example:
```
namespace Drupal\my_custom_module\Plugin\Layout;

use Drupal\Core\Layout\LayoutDefault;

/**
 * A very advanced custom layout.
 *
 * @Layout(
 *   id = "advanced_layout_4",
 *   label = @Translation("Advanced Layout 4"),
 *   category = @Translation("My Layouts"),
 *   template = "templates/advanced-layout-4",
 *   library = "my_custom_module/advanced-layout-library",
 *   regions = {
 *     "main" = {
 *       "label" = @Translation("Main content"),
 *     }
 *   }
 * )
 */
class AdvancedLayout4 extends LayoutDefault {
  // Override any methods you'd like to customize here!
}
```

## Themeing

Each page in Drupal is composed of page regions. These define areas such as 'banner', 'footer', and 'sidebar' and can be considered the "C shell" around the main page content which lives in its own ''content' region. 

Within the content region layout builder subdivides additional regions in which blocks of content can be placed. These blocks of content are typically composed of field data from the particular entity being loaded, but can contain other non-entity data as well. 

These content "sub-regions" are what the Layout Builder defines as a layout.


Multiple layouts can be added to the content regions. Layouts are stored in stackable content areas called "sections". Each section (which contains a layout), is able do be dragged and ordered by the user. 


For Example:

You have a content region contains two sections. 

The first section makes use of the 'Two Column Layout', which defines two horizonally aligned sub-regions where blocks of content may be embedded. THe first sub-region fills 25% of the row. The Second sub-region fills the remaining 75%.

The second section makes use of the 'Three Column Layout' which defines three equally distributed sub-regions where blocks may be placed.

    {% if content.first %}
      <div {{ region_attributes.first.addClass('layout__region', 'layout__region--first') }}>
        {{ content.first }}
      </div>
    {% endif %}



🛑 https://www.drupal.org/project/drupal/issues/2982720:
While theming with Layout Builder enabled, the fields in the content twig variable is overridden with the _layout_builder which wrap and encode the fields using a generated id as key. This makes the rendering of specific field require either a 'hack' by accessing the raw field value or some additional hooks/modules in order to render the field, making the process unoptimal.

Because Layout Builder is now enabled on a per entity [basis](https://www.drupal.org/project/drupal/issues/2936358) this is only affects those entitys making use of Layout Builder.
## Known Issues
### Translations
There is currently a blocker ticket and patch in place to allow layout overrides to work with translations: https://www.drupal.org/project/drupal/issues/2946333 Currently dependent upon: https://www.drupal.org/project/drupal/issues/3004536

## Layout Template Suggestions
https://www.drupal.org/project/drupal/issues/2911996:
Layout discovery doesn't load layout suggestions unless the layout definition is prefixed with layout__ and the template with layout--.

### Workflow/Revisions
Currently there are a number of open tickets regarding or related to revisions, and content moderation that affect LB. e.g When layout changes are saved, any existing pending revision (ie. draft) gets pushed to past-revision status in favor of a new revision that applies layout changes to the active revision. https://www.drupal.org/project/drupal/issues/2942675 (8.7 Blocker for table) as well as https://www.drupal.org/project/drupal/issues/2973860

There is talk of moving per entity layout overrides into an entity form to better support content moderation, and for the ability to attach to a workflow state. 

https://www.drupal.org/project/drupal/issues/3004536
https://www.drupal.org/project/drupal/issues/2973382
https://www.drupal.org/project/drupal/issues/2973382#comment-12816101


## Required Patches for CGOV Implementation

## CGOV Implementation Strategy

As of now Layout Builder shall be used only for the Home and Landing and Page content type. 

Layouts will be registered within the cgov_common theme in the cgov_common.layouts.yml file.

Layout registration is located in the following location:
 * profiles
   * themes
    * custom
      * cgov
         * cgov_common
           * **cgov_common.layouts.yml**


Libraries associated with the layouts will be defined in the cgov_common.libraries.yml file:
 * profiles
   * custom
     * cgov_site
       * themes
         * custom
           * cgov
             * cgov_common
               * **cgov_common.libraries.yml**

Layouts shall be stored in the layouts / sub-folder within the theme
e.g:
 * profiles
   * custom
     * cgov_site
       * themes
         * custom
           * cgov
             * cgov_common
               * templates
                 * layout
                   * layout_builder
                     * cgov_home_landing
                       * **feature-card-row.twig**



# Restricting layout builder options

Currently using the Layout Builder Restrictions module, additional restrictions can be placed on available layout slots:

    *  Blocks available for placement
    *  Layouts available for Section

There is also currently an outstanding ticket which aims to allow third party settings for section components (https://www.drupal.org/project/drupal/issues/2942661) . Third party settings allow you to attach additional configuration to configuration entities.  In this case and option could be to limit the allowable sections or blocks.


## Alternatives to Layout Builder (**🛑TODO: Rationale for exclusion**)
 The following alternatives were 
 * Paragraphs
 * Display Suite
 * Panels 

