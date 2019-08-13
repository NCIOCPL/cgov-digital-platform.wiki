## Overview
Application Modules allow us to embed applications within a section of the web site. Additionally, content owners should be able to manage the contents above and below the modules as well.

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