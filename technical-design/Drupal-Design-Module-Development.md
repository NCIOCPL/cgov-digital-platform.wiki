This document contains our best practices for module development on the platform.

# Managing Module Configuration
Much of the initial site buildout is a combination of configuration changes via the Admin UI, and most of the time, little PHP development. **As you change configuration through the UI, it is persisted in the database and NOT the file system.** As a developer, when you make a configuration change, you must export it into the code base. Our approach for managing the configuration of the platform is to package the configuration into the discrete modules which represent a feature of the platform. For example:
* the Article content type module (cgov_article) contains only those configuration items needed by the Article content type. 
* Configuration for common item, such as field storage for fields that are shared across types, are packaged up into the Core (cgov_core)

**TWO IMPORTANT NOTES:** 
* A seemingly small configuration change to an item may affect many configuration files!!
* **CONFIGURATION CHANGES ONLY AFFECT NEW INSTALLATIONS**

# So How Can I Keep Track of What Changed?
The "easiest" way is to adhere to the following process:
* Start with a clean branch off of an up to date development branch. (e.g. branch off `develop`)
* Start your container, and get into a shell
* Run `blt setup` to install a fresh instance
* Export a baseline config
  * `drupal config:export --directory="./files-private/baseline-config" --remove-uuid --remove-config-hash`
* Make UI changes
* Export the feature config
  * `drupal config:export --directory="./files-private/feature-config" --remove-uuid --remove-config-hash`
* Diff the two folders to see what configuration changes occurred.



# I Made a Configuration Change to An Existing Module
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
