# Editorial Workflow Workflow

[Back to index](cm_doc_workflows_index.md)

* **ID:** editorial_workflow
* **Type:** content_moderation

## Workflow Diagram

```mermaid
stateDiagram-v2
    %% Color coding for states
    classDef published fill:#0074D9,color:#ffffff,stroke:#004b8c,stroke-width:1px
    classDef unpublished fill:#FF851B,color:#000000,stroke:#cc5500,stroke-width:1px
    classDef publishedDefault fill:#0074D9,color:#ffffff,stroke:#004b8c,stroke-width:6px
    classDef unpublishedDefault fill:#FF851B,color:#000000,stroke:#cc5500,stroke-width:6px
    classDef effectivelyPublished fill:#0074D9,color:#ffffff,stroke:#004b8c,stroke-width:4px,stroke-dasharray:5 5
    classDef startState fill:#4CAF50,color:#ffffff,stroke:#2E7D32,stroke-width:2px
    [*] --> draft
    draft : "Draft"
    review : "Review"
    published : "Published"
    editing : "Editing"
    post_publication_review : "Post-Publication Review"
    archive_requested : "Archive Requested"
    archived : "Archived"
    class draft startState
    draft --> draft : "Back To Draft"
    review --> draft : "Back To Draft"
    draft --> review : "Submit for Review"
    review --> published : "Publish"
    draft --> published : "Quick Publish"
    published --> editing : "Revise Published Content"
    editing --> post_publication_review : "Submit for Review"
    editing --> editing : "Back To Editing"
    post_publication_review --> editing : "Back To Editing"
    post_publication_review --> published : "Publish"
    editing --> published : "Quick Publish"
    published --> archive_requested : "Request Archive"
    archive_requested --> archived : "Approve Archive Request"
    archive_requested --> published : "Reject Archive Request"
    archived --> draft : "Resurrect Archived Content"
    class published publishedDefault
    class archived unpublishedDefault
    class draft,review,editing,post_publication_review,archive_requested unpublished
    class editing,archive_requested,post_publication_review effectivelyPublished
```

<p><strong>Initial State:</strong> Draft (draft)</p>

<div class="workflow-legend">
<p><strong>Legend:</strong></p>
<ul>
  <li><span style="background-color:#0074D9; color:#ffffff; padding:0 5px; border-radius:3px; border:1px solid #004b8c;">■</span> Published states - Content is visible to all users</li>
  <li><span style="background-color:#FF851B; color:#000000; padding:0 5px; border-radius:3px; border:1px solid #cc5500;">■</span> Unpublished states - Content is not publicly visible</li>
  <li><span style="background-color:#0074D9; color:#ffffff; padding:0 5px; border-radius:3px; border:3px solid #004b8c;">■</span>/<span style="background-color:#FF851B; color:#000000; padding:0 5px; border-radius:3px; border:3px solid #cc5500;">■</span> Bold border - Default revision states (content becomes the default revision)</li>
  <li><span style="background-color:#0074D9; color:#ffffff; padding:0 5px; border-radius:3px; border:4px dashed #004b8c;">■</span> Dashed border - Effectively published states (content is available on the website due to workflow path)</li>
  <li><span style="background-color:#4CAF50; color:#ffffff; padding:0 5px; border-radius:3px; border:1px solid #2E7D32;">■</span> Green - Initial state for new content</li>
</ul>
</div>

## Applied To

| Entity Type | Bundle |
|------------|--------|
| node | [cgov_application_page](../content_entities/bundles/node/cgov_application_page.md) |
| node | [cgov_article](../content_entities/bundles/node/cgov_article.md) |
| node | [cgov_biography](../content_entities/bundles/node/cgov_biography.md) |
| node | [cgov_blog_post](../content_entities/bundles/node/cgov_blog_post.md) |
| node | [cgov_blog_series](../content_entities/bundles/node/cgov_blog_series.md) |
| node | [cgov_cancer_center](../content_entities/bundles/node/cgov_cancer_center.md) |
| node | [cgov_cancer_research](../content_entities/bundles/node/cgov_cancer_research.md) |
| node | [cgov_cthp](../content_entities/bundles/node/cgov_cthp.md) |
| node | [cgov_event](../content_entities/bundles/node/cgov_event.md) |
| node | [cgov_home_landing](../content_entities/bundles/node/cgov_home_landing.md) |
| node | [cgov_mini_landing](../content_entities/bundles/node/cgov_mini_landing.md) |
| node | [cgov_press_release](../content_entities/bundles/node/cgov_press_release.md) |
| media | [cgov_file](../content_entities/bundles/media/cgov_file.md) |
| media | [cgov_infographic](../content_entities/bundles/media/cgov_infographic.md) |
| media | [cgov_video](../content_entities/bundles/media/cgov_video.md) |

## Transitions

| Transition ID | Label | From State | To State |
|--------------|-------|------------|----------|
| back_to_draft | Back To Draft | draft, review | draft |
| request_review | Submit for Review | draft | review |
| publish | Publish | review | published |
| quick_publish | Quick Publish | draft | published |
| revise | Revise Published Content | published | editing |
| request_review_pub | Submit for Review | editing | post_publication_review |
| back_to_editing | Back To Editing | editing, post_publication_review | editing |
| approve | Publish | post_publication_review | published |
| quick_publish_replace | Quick Publish | editing | published |
| request_archive | Request Archive | published | archive_requested |
| approve_archive | Approve Archive Request | archive_requested | archived |
| reject_archive | Reject Archive Request | archive_requested | published |
| resurrect_archived_content | Resurrect Archived Content | archived | draft |
## Transition Permissions

| Transition | From → To | Content Author | Content Editor | Image Manager | Advanced Editor | Blog Manager | Layout Manager | Site Admin | PDQ Importer | Admin UI | Content Previewer |
|-----------|-----------|------------|------------|------------|------------|------------|------------|------------|------------|------------|------------|
| Back To Draft | draft, review → draft | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Submit for Review | draft → review | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Publish | review → published | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Quick Publish | draft → published | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Revise Published Content | published → editing | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Submit for Review | editing → post_publication_review | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Back To Editing | editing, post_publication_review → editing | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Publish | post_publication_review → published | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Quick Publish | editing → published | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Request Archive | published → archive_requested | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Approve Archive Request | archive_requested → archived | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Reject Archive Request | archive_requested → published | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Resurrect Archived Content | archived → draft | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

✅ - Has permission | ❌ - Does not have permission



---

*Generated on: 2025-07-10 09:37:38 EDT*
