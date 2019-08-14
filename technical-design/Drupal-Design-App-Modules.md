## Overview
Application Modules allow us to embed applications within a section of the web site. Additionally, content owners should be able to manage the contents above and below the modules as well.

### Key Requirements
There are key requirements which apply to most of the application modules which will drive the design. Any approach that does not take these requirements into account will not be able to support our needs.

1. Applications must live within the navigation structure of the web site
   * Many of these are highlighted in the navigation, which only allow nodes as a landing page
2. Some components of the modules must be indexable by search engines, and those must be rendered server side.
3. Those components that must be indexable also need metadata based on the applications state, not the data within the CMS

## Routing
An application module should own all the routes it needs under a certain URL. For example the dictionary module owns:
* /publications/dictionaries/cancer-terms
* /publications/dictionaries/cancer-terms/def/*

### Mapping the application routes to our Application Page node
Within Drupal a single web page exists with a route /node/123 and can have an alias, /foo/bar. So we must make Drupal listen for more than just the alias for our application pages. When a url is requested, Drupal manipulates the incoming path in order to determine which route should be used. This is done through a class implementing the InboundPathProcessorInterface. See [Drupaly Things](Drupaly-Things) for more information on this interaction.

#### Proposed approach



1. Create a Class that implements the InboundPathProcessorInterface

Each Node on our site is required to have an alias, as such, the system "knows" the base url of any application.

This could be fetched either by:
* Join the Node table to the alias table and filter on the Node bundle.


### Routing within the application module
#### Client Side
For react only apps this is simple as the app handles everything client side.

#### Server Side & Hybrid Apps
For these apps the server 



# Server Side Rendering
* Each App Module could be created as a Configuration Entity
  * This allows for some configuration settings for the specific module, but nothing in the UI - you are just referencing a block of code.
* OR, the appmodule could be a plugin type, and developers implement plugins

* How do we associate the node with a module?
  * We can create an appmodule field that allows a user to:
    * Select an app module -> this is via discovery
    * Enter an instance configuration -> this could be built via a method on the plugin. Stored as serialized data.
  * This would give us a hook to render the contents as the DisplayWidget needs to build a view.
    * Hrmm... when loading the data could we fetch any data??


* We have the Preprocessor that sets up the App Module Context.
* We could subscribe to some event if we are a module, which could
  handle the loading of the requested object. We would have to know
  the app module on a page to load that.

  I am thinking this thing could work like a block.
  But how do we sneak in page attachment events and such? It really is like we need to load the data and whatnot before we get to the build - of course when does that happen?
  
  I guess we know the node that we are on in the event handlers. So we could lookup the reference field, load the module, initialize it, and then hold the reference for the build.