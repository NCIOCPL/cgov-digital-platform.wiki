# Front-End

## Templates
### **Don't** add content within templates. 
* Strings such as "On This Page" are ok. 
* Blocks of content such as the public reuse or commenting block are not. This is due to the fact that:
  * Content owners "own" that content and should be able to update it when the need arises.
  * Embedding it in templates means that we cannot have different blocks for different sites.
### **Do** translate any strings added in templates.
This should **always** be done through the translation systems. `{% trans %}Your Text{% endtrans %}` or `t()`
### **Don't** use preprocessors for manipulating content structures.
Preprocessors should be the last line of defense for manipulating content structures. For content types that we create, we have alternate ways of manipulating the content object. Such alternatives could be:
* `hook_ENTITY_TYPE_view()` or `hook_ENTITY_TYPE_view_alter()`
* Field Formatters
* Pseudofields + formatter

Additionally, since we are working on multiple themes, it is *extremely* important to think about how a preprocessor maps to content types that may not be used in a theme. It becomes more complex to manage. When the alterations are with the content types, it is:
* Available to any theme that could use that content type
* Available to any third party theme developer.

### Field Handling
#### Don't check if a field is empty just to output the field
**BAD**
```
{% if content.field_to_display[0] %}
   {{content.field_to_display}}
{% endif %}
```
**GOOD**
```
{{content.field_to_display}}
```



#### Use Field 

## CSS
* **Don't** target entity identifiers