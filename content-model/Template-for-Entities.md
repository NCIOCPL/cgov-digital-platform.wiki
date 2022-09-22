_Overall description of the item for documentation in the content model. This documentation is for us, so background can be helpful. In some cases you may have more than 1 type defined in the file, but for the most part one type one file. An example of when a file has multiple types is the Internal/External/Media Links paragraph type._

## Naming
* **Display Name:** _The name content editors will see_
* **Machine-readable Name:** *The name drupal developers will see, either cgov_XXX, pdq_XXX, or ncids_XXX*

## Description
_This is the description content editors will see._

## Fields
### Common Fields
_Create a list of links to the specific anchor for the field in the Common Field files e.g,_
* [Syndicate](common-fields#syndicate)
* ...

### Unique Fields to This Content Type
_ This is a set of headings for each of the local fields _

#### Field 1
>_**NOTE:** This list of items is for all field types. Each specific type will have additional parameters and they should be supplied as well. Take a look at live examples for now until we create documentation for each field._ 
- **Field Name:** *The name the developer sees e.g., field_some_field*
- **Label:** _The name the content editor sees_ 
- **Type**: _The Drupal field type e.g., Plain text_ 
- **Required:** _Yes or No_
- **Tooltip Text:** _Additional descriptive text the content editors see_
- **Cardinality:** _The number of items the user can create for this field. Usually 1 unless it is some sort of list._ 
- **Translatable:** _Should this field be marked as something that would show on a Spanish translation? NOTE: Not all entity types are translatable, for example Paragraphs_

## Form Display Order
_This is the order that content editors should see the fields_
* _Field 1_
* _Field 2_

---

## Field Type Templates

### Text (Plain)
This is a plain text field with nothing special.
- **Max Length**: _The maximum length for the text_

### Image -- TBD


