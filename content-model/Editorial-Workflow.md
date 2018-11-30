## Roles & Permissions

* Layout Manager
  * edit home and landing pages
  * edit cancer type home pages
* Content Author:
  * create content 
  * edit content
  * submit content for review
  * translate content
  * submit for archiving
  * delete content (**only if content was created in draft and has never been published**)
* Content Editor (Inherits perms from author)
  * approve content for publishing
  * approve content for archiving
* Advanced Editor (Inherits perms from Content Editor)
  * manage site structure
  * permanently delete content
  * publish straight from draft
  * publish straight from editing existing content
* Site Admin
  * Add users
  * Remove users
  * Update user password
  * View error logs

## Workflow States and Transitions

* Draft - Initial state for all new content
  * Transitions:
    * [ROLE] (TO STATE) - DISPLAY NAME
    * [Editor] (In Review) - Submit for Review
* In Review - 
  * Transitions:
    * [Approver] (Published) - Approve for Publishing
   
[[/images/diagrams/workflow/editorial-workflow/editorial-workflow.png|Editorial Workflow]]
