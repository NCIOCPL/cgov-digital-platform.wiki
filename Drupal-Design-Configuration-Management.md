As noted in [Module Design](Drupal-Design-Module-Design), a module should only contain the code and configuration required by that feature.

## Exceptions to Configuration Files
There are a number of cases where we cannot, or should not, set options in the configuration files directly. This is because circular dependencies will be introduced, OR the config that is being updated no longer allows us to separate functional pieces.

### Entity Reference (ER) Fields
When attaching an ER field to an entity (`field.field...yml`) the UI forces you to select the bundle types that are allowed. Doing so makes the ER field dependent on those bundles, and that is problematic as it can lead to circular dependencies.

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