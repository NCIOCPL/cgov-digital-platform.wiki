
## Field Setup and Validation
**Create Site Section Vocabulary**#173 

**Approach: **
* Creates an Out of the box Drupal taxonomy with the fields listed.
* The Cgov YAML Content Module will be used to define a base taxonomy we can use for testing the site structure

Key Consideration: Full list of fields  is still TBD

**Create Pretty URL**#174 

** Approach: **
* Create a common Pretty URL Field with the standard Cgov approach
https://github.com/NCIOCPL/cgov-digital-platform/wiki/Creating-Shared-Fields

**Validation for Pretty URL and Site Structure**#175 

**Approach:** A custom validation constraint will be created on a field by field basis. 

https://www.drupal.org/docs/8/api/entity-validation-api/providing-a-custom-validation-constraint


**Create Site Section**#176

**Approach:**
The Site Section will be a Drupal drop down list  populated by taxonomy from #173 that contains the Site Section Name to be displayed it the left navigation.

* Dependencies/blockers
	#173


**Create Path Auto** #184
Approach: 

Enable the Path Auto Module

Using custom tokens and hook_token we will generate the full path alias. E.g:

``/**
 * Implements hook_tokens().
 */
function nci_base_tokens($type, $tokens, array $data, array $options, BubbleableMetadata $bubbleable_metadata) {

  $replacements = [];

  if ($type == 'array' && !empty($data['array']) && is_array($data['array'])) {

    $array = $data['array'];

    foreach ($tokens as $name => $original) {
      switch ($name) {
        case 'nci-join-path':

          $values = [];
          foreach (token_element_children($array) as $key) {
            \Drupal::logger('NCI BASE')->notice('Processing nci-join-path Token');
            $term = \Drupal::entityTypeManager()->getStorage('taxonomy_term')->load($key);
            $value = $term->get('field_url_name')->value;
            $values[] = $value;
          }
          $replacements[$original] = implode('/', $values);

          break;

        case 'tail':
          $tail = array_shift($array, TRUE);
          $replacements[$original] = token_render_array($tail, $options);

          break;
      }
    }
  }
  return $replacements;
}
``



Key Consideration:
* To what degree are we parsing the tail of the URL. Are we keeping” the, and, a and etc..”




## Attaching Fields
The following tickets all relate to attaching the fields created above to entities within the system. Theapproach will be the same.

Approach:  Attach the fields to the content type withe the standard Cgov approach https://github.com/NCIOCPL/cgov-digital-platform/wiki/Creating-Shared-Fields

Attach Site Section to Home/Landing Page Type with Validation#183 
Attach Site Section to Article Type with Validation#181 
Attach Pretty URL to Home/Landing Page Content Type with Validation #182
Attach Pretty URL to Article Content Type with Validation#180 

* Dependencies/blockers
	#173, #174, #176, #184


