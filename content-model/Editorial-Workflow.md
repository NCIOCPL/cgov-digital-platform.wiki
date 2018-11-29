## Roles & Permissions

* Content Author- Can:
  * create content; 
  * can edit content; 
  * can submit content for review
  * can translate content
  * submit for archiving
* Content Editor (Inherits perms from author)
  * approve content for publishing
  * approve content for archiving
* Site Manager (inherits perms from approver)
  * manage site structure 

## Workflow States and Transitions

* Draft - Initial state for all new content
  * Transitions:
    * [ROLE] (TO STATE) - DISPLAY NAME
    * [Editor] (In Review) - Submit for Review
* In Review - 
  * Transitions:
    * [Approver] (Published) - Approve for Publishing
   
[[/images/diagrams/workflow/editorial-workflow/editorial-workflow.png|Editorial Workflow]]
