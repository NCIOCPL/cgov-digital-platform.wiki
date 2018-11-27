## Module Summary
Layout Builder is the new experimental module in Drupal core which provides an alternate way to customize and configure layouts. 

At its core Layout Builder allows users to customize the display modes of rendered entities by placing fields and blocks in regions.

Compare this to the Field Layout module which allows users to configure the display and form display by arranging fields in columns.

Layout Builder currently is built upon the Drupal 8 Layout API. Before the Layout APIs integration's into core,   modules would register themselves using the API module (Layout Pugin)[https://www.drupal.org/project/layout_plugin] https://www.drupal.org/node/2578731

With the addition of Layout Builder and the Layout API to core, comes an additional Layout Discovery module, which allows modules or themes to register layouts, and for other modules to list the available layouts and render them.

Layout Plugin is therefore no longer the recommended approach and, due to conflicts, Layout Plugin and Layout Discovery cannot both be enabled at the same time. 

As per Drupal 8 community Standards, the Layout Builder module aims to provide core functionality, leaving other customization to contrib modules. 

Modules to note include the following:
(Layout Library)[https://www.drupal.org/project/layout_library]
The layout library module aims to demonstrate core functions applied to Layout Builder in order to achieve greater customization than provided by the core module.
    * Site builders can create and deploy pre-defined layouts for each entity-type and bundle combination.
    * Content editors can pick from existing layouts.
    * Site admins can prevent content-editors from creating their own bespoke layouts but give them the ability to customize layouts on a per-content-item basis.



Layout API
https://www.drupal.org/docs/8/api/layout-api

## Underlying Implementation

## Layout Registration

### *layouts.yml file
The simplest way to register a layout definition is to create a *.layouts.yml for the module or theme which gets automatically registered by Drupal. The layout specifies a twig template which which outputs the content of each region.

If you are using the same template to render multiple layouts templates can selected using hook theme in the module or theme. For example  After registering the .layouts.yml file use the machine name for the hook instead of the template name.

### PHP Class with Annotations
If you have a one-off layout that uses a custom class, it can be easier register it in PHP with annotations
To do this, you put a @Layout annotation above the layout class using the same keys as in the *.layouts.yml. 

For example:
``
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
``

###

Each layout definition must have the following keys:

**label**
    The human-readable name of the layout.
**category**
    The human-readable category to which the layout belongs.
**regions**
    Array of regions in the layout. The keys are the regions' machine names and the
    values are sub-arrays containing the following elements:

        label (required): The human-readable name of the region.

**theme**
    If specified, the theme hook which will be used to render this layout. It's
    expected that the module or theme which registers the layout will also register this
    theme hook. If you use this key, you cannot use template.
**template**
    If specified, the template to use to render the layout, relative to the given
    path, without the .html.twig extension. If given, the template will be
    automagically registered with the theme system. If you use this key, you cannot use
    theme. 

### Storage
Currently there appear to be two storage strategies:
For default layouts, the layout is stored in an entity view display.
For layout overrides, the layout is stored in a field on the content entity.

Additional storage options should be feasible pening : https://www.drupal.org/project/drupal/issues/2976148

##Known Issues
### Translations

### Revisions


## Required Patches for CGOV Implementation

## CGOV Implementation Strategy

