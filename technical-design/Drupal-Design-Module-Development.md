# Best Practices for Module Development

## Managing Configuration
Much of Drupal "development" is a combination of configuration changes via the Admin UI, and most of the time, little PHP development. Our modules 

* Use [update hooks](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Extension%21module.api.php/function/hook_update_N/8.6.x) for updating configuration or enabling functionality. 

## Config Diffing Notes
From web container:
Export baseline:
`drupal config:export --directory="./files-private/baseline-config" --remove-uuid --remove-config-hash`

## Configuration Management
If you see the error
```
Configuration objects (FILE LIST) provided by cgov_core already exist in active config  
  uration   
```
It is most likely that you are copied out an exported configuration that is installed by another module. You should not include any configurations that are provided by other modules.
