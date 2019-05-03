The profile's initial configuration will be managed in modules. This configuration is used only one time - when a site is installed. Additional changes after that point are not reflected in the configuration. When modifying the configuration, the module's config/install files must be updated to reflect the change for new sites, AS WELL AS modify the module's install file's update hook to modify existing sites.

## Exceptions to Configuration Files
There are a number of cases where we cannot, or should not, set options in the configuration files directly.

### Entity Reference Fields

### Role Permissions

### Workflow