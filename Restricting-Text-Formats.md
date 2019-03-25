

Each module that has text formats should implement the following in their .module file:

```
function cgov_MODULE_NAME_field_widget_form_alter(&$element, $form_state, $context) {
  // Maps field names to an array containing a single format.
  $map = [
    '<field_XXX>' => ['<text_format_machine_name>'],
    '<field_YYY>' => ['<text_format_machine_name>'],
  ];
  $formHelper = \Drupal::service('cgov_util.form_tools');
  $formHelper->allowTextFormats($map, $element, $context);
}
```

