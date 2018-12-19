1. Export a baseline config
   * `drupal config:export --directory="../files-private/baseline-config" --remove-uuid --remove-config-hash`
1. Launch the Drupal UI
1. In the Drupal UI, create a throwaway type.
   1. `Structure` > `Content types` > `Add content type`
   1. Enter a name (e.g. "Junk Type")
   1. Click "Save and manage fields."
1. Delete the automatically created `body` field.
   1.1. Choose "Delete" from the dropdown button in the "Operations" column.
   1.1. Confirm the deletion.
1. Click the "Add field" button.
1. Choose a type for the new field.

