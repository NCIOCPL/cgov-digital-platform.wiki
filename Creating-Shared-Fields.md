Creating shared fields has two major parts. First the field's configuration is created, and then it's added to the `cgov_core` installation profile in order to make it available when the CancerGov Drupal instance is set up.

# Creating the field configuration

1. Export a baseline config
   * From inside the `web` container, run the command: 
     ```
     drupal config:export --directory="../files-private/baseline-config" --remove-uuid --remove-config-hash
     ````
1. Launch the Drupal UI
1. In the Drupal UI, create a throwaway type.
   1. `Structure` > `Content types` > `Add content type`
   1. Enter a name (e.g. "Junk Type")
   1. Click "Save and manage fields."
1. Delete the automatically created `body` field.
   1. Choose "Delete" from the dropdown button in the "Operations" column.
   1. Confirm the deletion.
1. Click the "Add field" button.
1. Choose a type for the new field.
1. Enter the label (e.g. "My Text Field").
   * **Note:** The label becomes the default "Machine name", you can edit this as needed. If the label was
     "My Text Field" then the field's machine name would be `my_text_field`. You'll need this below.
1. Click the "Save and continue" button.
1. Set other field settings as needed.
1. Click the "Save field settings" button.
   * **NOTE:** There's no need to set the "Help text" at this point. Help text is actually defined when the
     field is attached to a node type.
1. Click the "Save settings" button.
   * At this point, you'll be back to the type's list of fields.
1. Export the updated configuration.
   * From inside the `web` container, run the command: 
     ```
     drupal config:export --directory="../files-private/feature-config" --remove-uuid --remove-config-hash`
     ```
   * **NOTE:** This is *almost* the same command as before, but the directory argument is changed.

# Preserving the field configuration

