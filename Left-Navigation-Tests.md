Section Nav Root
Field Name: field_section_nav_root
Label: Section Nav Root
Type: Checkbox
Max Characters:
Required: No
Validation Rules:
Defaults to not checked
Cardinality:
Translatable:
Migration Rule: This is true (checked) if the source navon has a section nav content item slotted into the section nav slot. Assumption: The root of the section nav is the same as the navon that it is slotted into.
Number of Levels to Display
Field Name: field_levels_to_display
Label: Number of Levels to Display
Type: Text box
Max Characters:
Required: Yes (if section nav root is checked)
Validation Rules:
Only allows numbers of 1-5
If section is set as nav root, default to display 5 levels deep
User has the ability to edit this number to be less than 5
If section is not set as nav root, do not show this option to set # of levels to display
Cardinality: 1
Translatable:
Migration Rule: This is the number of levels to display for the section nav that is slotted into the source navon's section nav slot