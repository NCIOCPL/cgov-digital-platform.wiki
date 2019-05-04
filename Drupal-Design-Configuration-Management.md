The profile's initial configuration will be managed in modules. This configuration is used only one time - when a site is installed. Additional changes after that point are not reflected in the configuration. When modifying the configuration, the module's config/install files must be updated to reflect the change for new sites, AS WELL AS modify the module's install file's update hook to modify existing sites.

## Exceptions to Configuration Files
There are a number of cases where we cannot, or should not, set options in the configuration files directly.

### Entity Reference Fields

### Role Permissions
Role permissions should be attached to roles in the module.install file with `hook_install`. The Cgov tools has a helper function that can help with this.

```php
function my_module_install() {
  $siteHelper = \Drupal::service('cgov_core.tools');

  $perms = [
    'role1' => [
      'permission 1',
      'permission 2',
    ],
    'role2' => [
      'permission 3',
    ],
  ];

  $siteHelper->addRolePermissions($perms);
}
```

### Workflow