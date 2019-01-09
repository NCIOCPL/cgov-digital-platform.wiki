## Roles & Permissions

* Layout Manager
  * edit home and landing pages
  * edit cancer type home pages
* Image Manager
  * Create image
  * Edit image
  * Publish image
  * Archive (or delete) image?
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
* Site Admin (inherits perms from Site Admin)
  * Add users
  * Remove users
  * Update user password
  * View error logs
* Super Admin (6 people max) - inherits perms from site admin
  * Delete content at any state
  * 


## Validations on Transition 
* If a content item is in review by an editor, and the author then edits and submits a new revision, the content editor should not be able to send the older revision to publish (error message with outdated revision)


## Workflow States and Transitions

* Draft - Initial state for all new content (editable)
  * Transitions:
    * [ROLE] (TO STATE) - DISPLAY NAME
    * [Editor] (In Review) - Submit for Review
* In Review (view only) 
  * Transitions:
    * [Approver] (Published) - Approve for Publishing

[[/images/diagrams/workflow/editorial-workflow/editorial-workflow.png|Editorial Workflow]]
