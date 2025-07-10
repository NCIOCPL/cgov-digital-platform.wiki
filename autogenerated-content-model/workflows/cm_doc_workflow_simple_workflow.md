# Simple Workflow Workflow

[Back to index](cm_doc_workflows_index)

* **ID:** simple_workflow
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
    [*] --> published
    draft : "Draft"
    published : "Published"
    class published startState
    draft --> draft : "Create New Draft"
    published --> draft : "Create New Draft"
    draft --> published : "Publish"
    published --> published : "Publish"
    class published publishedDefault
    class draft unpublished
    class draft effectivelyPublished
```

<p><strong>Initial State:</strong> Published (published)</p>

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
| block_content | [cgov_external_link_block](cm_doc_entity_block_content_cgov_external_link_block) |
| block_content | [cgov_image_carousel](cm_doc_entity_block_content_cgov_image_carousel) |
| block_content | [cgov_video_carousel](cm_doc_entity_block_content_cgov_video_carousel) |
| block_content | [content_block](cm_doc_entity_block_content_content_block) |
| block_content | [ncids_mega_menu_content](cm_doc_entity_block_content_ncids_mega_menu_content) |
| block_content | [raw_html_block](cm_doc_entity_block_content_raw_html_block) |
| media | [cgov_contextual_image](cm_doc_entity_media_cgov_contextual_image) |
| media | [cgov_image](cm_doc_entity_media_cgov_image) |

## Transitions

| Transition ID | Label | From State | To State |
|--------------|-------|------------|----------|
| create_new_draft | Create New Draft | draft, published | draft |
| publish | Publish | draft, published | published |
## Transition Permissions

| Transition | From → To | Content Author | Content Editor | Image Manager | Advanced Editor | Blog Manager | Layout Manager | Site Admin | PDQ Importer | Admin UI | Content Previewer |
|-----------|-----------|------------|------------|------------|------------|------------|------------|------------|------------|------------|------------|
| Create New Draft | draft, published → draft | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Publish | draft, published → published | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

✅ - Has permission | ❌ - Does not have permission



---

*Generated on: 2025-07-10 10:02:40 EDT*
