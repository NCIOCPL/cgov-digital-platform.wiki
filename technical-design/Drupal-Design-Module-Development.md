# Best Practices for Module Development

* Use [update hooks](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Extension%21module.api.php/function/hook_update_N/8.6.x) for updating configuration or enabling functionality. 

## Config Diffing Notes
From web container:
Export baseline:
`drupal config:export --directory="./files-private/baseline-config" --remove-uuid --remove-config-hash`

