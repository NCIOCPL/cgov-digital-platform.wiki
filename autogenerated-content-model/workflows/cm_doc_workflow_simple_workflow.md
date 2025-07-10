# Simple Workflow Workflow

[Back to index](cm_doc_workflows_index.md)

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
| block_content | [cgov_external_link_block](../content_entities/bundles/block_content/cgov_external_link_block.md) |
| block_content | [cgov_image_carousel](../content_entities/bundles/block_content/cgov_image_carousel.md) |
| block_content | [cgov_video_carousel](../content_entities/bundles/block_content/cgov_video_carousel.md) |
| block_content | [content_block](../content_entities/bundles/block_content/content_block.md) |
| block_content | [ncids_mega_menu_content](../content_entities/bundles/block_content/ncids_mega_menu_content.md) |
| block_content | [raw_html_block](../content_entities/bundles/block_content/raw_html_block.md) |
| media | [cgov_contextual_image](../content_entities/bundles/media/cgov_contextual_image.md) |
| media | [cgov_image](../content_entities/bundles/media/cgov_image.md) |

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

*Generated on: 2025-07-10 09:37:38 EDT*
