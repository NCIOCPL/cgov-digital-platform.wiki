# Overview
Glossification is the act of taking a block of HTML markup, analyzing that block to find phrases that exist in the Cancer.gov Dictionary of Cancer Terms, and presenting an editor with a user interface to select which phrases they want to appear on the web site a dictionary popup links.

# Components 

## WYSIWYG Button
The WYSIWYG button is a CK Editor plugin that appears for certain WYSIWYG editor configurations. This can be seen in the following image:
[[/images/other/Glossification_Button.png|WYSIWYG Editor]]



## Dictionary Popup

## Glossifier API
The `glossifier` service scans an HTML fragment and identifies portions of that fragment which match entries in the NCI Dictionary of Cancer Terms. The service, which is available at `/pdq/api/glossifier`, takes three parameters, each of which is required, though the `dictionaries` and `languages` parameters can be empty arrays. The parameters and the returned result are encoded as `JSON` arrays.

See [the glossifier service API documentation](Glossifier-service-API) for more information.

## Glossary API