The profile's initial configuration will be managed in modules. This configuration is used only one time - when a site is installed. Additional changes after that point are not reflected in the configuration. When modifying the configuration, the module's config/install files must be updated to reflect the change for new sites, AS WELL AS modify the module's install file's update hook to modify existing sites.

## Exceptions to Configuration Files
There are a number of cases where we cannot, or should not, set options in the configuration files directly.

### Entity Reference Fields

### Role Permissions
Role permissions should be attached to roles in the module.install file with `hook_install`. The Cgov tools has a helper function that can help with this. An example of what to do in the hook is below.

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

If you have a Kernel test that uses permissions, then you will need to install your module and its dependencies. Normally we just install configs and schemas, but that does not execute the install hook. Below is a simple example:
```php
<?php
namespace Drupal\Tests\my_module\Kernel;
use Drupal\KernelTests\KernelTestBase;
use Drupal\Tests\node\Traits\NodeCreationTrait;
use Drupal\Tests\user\Traits\UserCreationTrait;
/**
 * Test my module.
 *
 * @group cgov
 * @group cgov_site
 */
class MyModuleTest extends KernelTestBase {
  use NodeCreationTrait;
  use UserCreationTrait;
  /**
   * {@inheritdoc}
   */
  public static $modules = [
    'system',
    'user',
  ];
  /**
   * Use our own profile instead of one from the standard distribution.
   *
   * @var string
   */
  protected $profile = 'cgov_site';

  /**
   * Users with role permissions to be tested.
   *
   * @var array
   */
  protected $users = [];

  /**
   * {@inheritdoc}
   */
  protected function setUp() {
    static::$configSchemaCheckerExclusions = CgovSchemaExclusions::$configSchemaCheckerExclusions;
    parent::setUp();
    // These are special and cannot be installed as a dependency
    // for this module. So we have to install their bits separately.
    $this->installEntitySchema('user');
    $this->installSchema('system', ['sequences']);
    $this->installConfig(['system', 'user']);
    // Install core and its dependencies.
    // This ensures that the install hook will fire, which sets up
    // the permissions for the roles we are testing below.
    \Drupal::service('module_installer')->install(['my_module']);
  }

  /**
   * Tests the module.
   */
  public function testMyModule() {
    $this->assertEquals(TRUE, TRUE);
  }
}
```

### Workflow