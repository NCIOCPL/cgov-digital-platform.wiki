Everything you wanted to know about how the CMS stores PDQ summaries, but were afraid to ask. Probably includes information you didn't really want to know, but I need to have written down because I can't keep it all in my head.

## TL;DR

The HTML for PDQ summary sections takes up the bulk of the space (about 5GiB mid-summer of 2020) in the Drupal database for cancer.gov, but there are no orphan rows for that data. The reason the HTML takes up so much space is that we preserve all revisions of the PDQ summaries. See [the section near the bottom](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Drupal-Storage-for-PDQ-Summaries#possible-pruning-approach) describing a possible approach to pruning older revisions of PDQ summaries.

## Tables

### `node`

One row for each summary. In the case of a Cancer Information Summary (CIS), the English original summary document and the Spanish translation document will share a single node, and thus a single row in this table, even though in the CDR there are two separate documents, each with its own unique CDR document ID.

#### Columns

| Name | Description |
| :-- | :-- |
| `nid` | primary key (unique auto-incrementing integer) |
| `vid` | integer for the node's current active revision |
| `type` | _pdq_cancer_information_summary_ or _pdq_drug_information_summary_ |
| `uuid` | universal unique ID |
| `langcode` | language code for the original language (en) (some day I'm hoping someone will explain to me why Drupal always defines the langcode column, which holds the ISO two-character language code, as a `VARCHAR(12)`) |

### `node_revision`

One row for each revision of each summary node. The revision number is stored in the vid column, and is unique for all nodes in the system. Oddly, the revision_timestamp carries the same value for all rows for a given PDQ node, which can't be right. An issue has been filed in [GitHub](https://github.com/NCIOCPL/cgov-digital-platform/issues/2630). Note that columns marked "foreign key" are really bogus foreign keys, as Drupal doesn't really implement them using foreign key constraints, even though logically they should. Interesting discussion of this table in [Drupal issue 2083451](https://www.drupal.org/node/2083451) (_cf._ esp. comment #6).

#### Columns

| Name | Description |
| :-- | :-- |
| `nid` | "foreign key" for `node` table |
| `vid` | primary key (auto-incrementing integer) |
| `langcode` | language code for the original language (en) |
| `revision_uid` | "foreign key" into the `users` table; the comment for this column is strange: "The ID of the target entity" but it's really supposed to be the user who created the revision (though we've seen odd cases where the tables had the user ID for different accounts than the ones the users say were logged on) |
| `revision_timestamp` | seconds since the Unix "era" (see note above, as well as https://www.drupal.org/project/drupal/issues/2869056) |
| `revision_log` | longtext, NULL for PDQ nodes |
| `revision_default` | 1\|0, added in Drupal 8.5 as a way to track whether a revision was default when originally created as part of [Drupal issue 2891215](https://www.drupal.org/project/drupal/issues/2891215); reading between the lines of the comments, it looks as if "revision_default" is an alias for "not a draft"; [Wim Leers](https://www.drupal.org/u/wim-leers) describes the column as ["mysterious"](https://www.drupal.org/project/drupal/issues/2933518#comment-12420746); of course, they didn't add a comment to the new column 😒 |

### `node_field_data`

One row for each of the node's languages, representing that language's current revision. This table is required for multilingual entities (note that the `pdq_drug_information_summary` type is defined as multilingual, even though those documents only exist in English).

#### Columns

| Name | Description |
| :-- | :-- |
| `nid` | "foreign key" into the `node` table |
| `vid` | "foreign key" into the `node_revision` table |
| `type` | _pdq_cancer_information_summary_ or _pdq_drug_information_summary_ (it's strange that this column is duplicated here from `node`, as it would seem impossible for the same node to have different types ("bundles") for each language) |
| `langcode` | _en_ or _es_ |
| `status` | 1 for published, 0 otherwise |
| `uid` | "foreign key" into the users table |
| `title` | title of the node for this language |
| `created` | seconds from the Unix epoch |
| `changed` | when the revision was last changed for this language (seconds from the Unix epoch) |
| `promote` | 0 for PDQ |
| `sticky` | 0 for PDQ |
| `default_langcode` | 1 for the English, 0 for the Spanish |
| `revision_translation_affected` | 1 or NULL; this column was introduced by [Drupal issue 2542748](https://www.drupal.org/project/drupal/issues/2542748); it is unfortunately not obvious just from reading that convoluted issue what the purpose of the column is; a better starting point would be [issue 2933518](https://www.drupal.org/project/drupal/issues/2933518), and even then you may find you need to look at [the code](https://git.drupalcode.org/project/drupal/blob/HEAD/core/lib/Drupal/Core/Entity/entity.api.php) for insight; as far as I can tell, you need to look at this column (and its equivalent in the node_field_revision table) to find out what the latest active revision is for each of a node's languages |
| `content_translation_source` | "und" |
| `content_translation_outdated` | 0 |

### `node_field_revision`

One row for each combination of revision and language for this node. Information from the latest row in this table for each language is replicated (along with the puzzlingly denormalized `type` column) in a corresponding row in the node_field_data table. This table is needed for any node type which is both revisionable and translatable (that is, "multilingual"), as is the case for PDQ data (as noted above, we pretend that drug information summaries can have more than one language). Fortunately, even though Drupal fails to set the `revision_timestamp` column of the `node_revision` table correctly, it does put the right value in the "changed" column of this table (most of the time; see notes in the revision history of the sample summary below). Unfortunately, this column's value isn't used in the UI's display of revisions, so all of the revisions appear to have been created simultaneously with the first revision. **Note**: we now have a [workaround](https://github.com/NCIOCPL/cgov-digital-platform/pull/3009) for the bug causing the `revision_timestamp` column to get the wrong value.

#### Columns

| Name | Description |
| :-- | :-- |
| `nid` | "foreign key" into the `node` table |
| `vid` | "foreign key" into the `node_revision` table; part of composite primary key |
| `langcode` | en or es; the other half of the composite primary key |
| `status` | 0\|1 |
| `uid` | "foreign key" into the `users` table |
| `title` | title of the node for this language/revision combination |
| `created` | seconds from the Unix epoch |
| `changed` | seconds from the Unix epoch |
| `promote` | 0 for PDQ |
| `sticky` | 0 for PDQ |
| `default_langcode` | 1 for the English, 0 for the Spanish |
| `revision_translation_affected` | 1 or NULL (see note above) |
| `content_translation_source` | "und" |
| `content_translation_outdated` | 0 |

### `content_moderation_state`

This is the core entity table for content moderation state entities.  It doesn't really carry any useful information directly; it's more glue for other tables. There's one row in this table for each node which is subject to content moderation.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | primary key |
| `revision_id` | current revision of the moderation state (not to be confused with the revision (or vid) of the moderated node) |
| `uuid` | universal unique ID string |
| `langcode` | always "en" |

### `content_moderation_state_revision`

A row gets added to this table each time a node translation transitions to a new moderation state. As with the `content_moderation_state` table, the `revision_id` is not the node's revision ID, but is instead the primary key for this table. And as with the `content_moderation_state` table, you won't find any useful information here. You instead have to look at one of the other two moderation state tables described below.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into the `content_moderation_state` table |
| `revision_id` | primary key for this table (not the node's revision ID) |
| `langcode` | always "en" for PDQ |
| `revision_default` | presumably the same as in the `node` table (see above) |

### `content_moderation_state_field_data`

This is the table you look at in order to find the current moderation state for a PDQ summary, because this table has the node's ID, which the `content_moderation_state` and `content_moderatation_state_revision` tables don't have. One row for each of the node's languages.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into the `content_moderation_state` table |
| `revision_id` | "foreign key" into the `content_moderation_state_revision` table; this is the current revision of the node's moderation (again, not to be confused with the node's current revision) |
| `langcode` | "en" or "es" |
| `uid` | "foreign key" into the `users` table |
| `workflow` | "pdq_workflow" |
| `moderation_state` | "published" or "draft" (payload for this table) |
| `content_entity_type_id` | "node" |
| `content_entity_id` | matches the `nid` of the node, and this (in combination with the `langcode`) is how we find the moderation state |
| `content_entity_revision_id` | the current revision of the node |
| `default_langcode` | 1 for English, 0 for Spanish |
| `revision_translation_affected` | 1 or NULL (see notes above for this column in the node tables) |

### `content_moderation_state_field_revision`

This is the historical version of the previous table. The structure is the same. One (or two, if there is a Spanish translation of the node's English summary) of the rows in this table for a given node will be replicated in the `content_moderation_state_field_data` table.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into the `content_moderation_state` table |
| `revision_id` | "foreign key" into the `content_moderation_state_revision` table; this is the current revision of the node's moderation (again, not to be confused with the node's current revision) |
| `langcode` | "en" or "es" |
| `uid` | "foreign key" into the `users` table |
| `workflow` | "pdq_workflow" |
| `moderation_state` | "published" or "draft" (payload for this table) |
| `content_entity_type_id` | "node" |
| `content_entity_id` | matches the `nid` of the node, and this (in combination with the `langcode`) is how we find the moderation state |
| `content_entity_revision_id` | the current revision of the node |
| `default_langcode` | 1 for English, 0 for Spanish |
| `revision_translation_affected` | 1 or NULL (see notes above for this column in the node tables) |

### Field Tables for PDQ Nodes
- `node__field_pdq_audience`
- `node__field_pdq_audio_id`
- `node__field_pdq_cdr_id`
- `node__field_pdq_pronunciation_key`
- `node__field_pdq_summary_type`
- `node__field_pdq_url`
- `node__field_pretty_url`
- `node__field_public_use`
- `node__field_related_resources`
- `node__field_site_section`
- `node__field_summary_sections`
- `node__field_title`

### Revision Field Tables for PDQ Nodes
- `node_revision__field_pdq_audience`
- `node_revision__field_pdq_audio_id`
- `node_revision__field_pdq_cdr_id`
- `node_revision__field_pdq_pronunciation_key`
- `node_revision__field_pdq_summary_type`
- `node_revision__field_pdq_url`
- `node_revision__field_pretty_url`
- `node_revision__field_public_use`
- `node_revision__field_related_resources`
- `node_revision__field_site_section`
- `node_revision__field_summary_sections`
- `node_revision__field_title`

### `node__field_pdq_cdr_id`
This is how we tie the CDR with the corresponding Drupal node ID.

#### Columns:

| Name | Description |
| :-- | :-- |
| `bundle` | _pdq_cancer_information_summary_ or _pdq_drug_information_summary_ |
| `deleted` | 0\|1 (always 0) |
| `entity_id` | "foreign key" into the `node` table |
| `revision_id` | "foreign key" into the `node_revision table` (current revision) |
| `langcode` | "en" or "es" |
| `delta` | 0 |
| `field_pdq_cdr_id_value` | integer for the CDR ID for this language |

### `node__field_summary_sections`
One row for each of the summary's current top-level sections in each of the languages. Don't be misled by the table name. Even though the fact that it's plural would lead you the think that a single row represents multiple sections, each section gets its own row in this table.

#### Columns

| Name | Description |
| :-- | :-- |
| `bundle` | "pdq_cancer_information_summary" |
| `deleted` | 1\|0 (Boolean flag); part of composite primary key (always 0) |
| `entity_id` | "foreign key" into `node` table; part of composite PK |
| `revision_id` | "foreign key" into `node_revision` table ("current" revision) |
| `langcode` | "en" or "es"; part of composite PK |
| `delta` | integer for position of section in summary; part of composite PK |
| `field_summary_sections_target_id` | "foreign key" into `paragraphs_item` table |
| `field_summary_sections_target_revision_id` | "foreign key" into `paragraphs_item_revision` table |

### `node_revision__field_summary_sections`
Same structure (and table-name oddity) as for the previous table. One row for each top-level section for each of the node's languages.

#### Columns

| Name | Description |
| :-- | :-- |
| `bundle` | "pdq_cancer_information_summary" |
| `deleted` | 1\|0 (Boolean flag); part of composite primary key (always 0) |
| `entity_id` | "foreign key" into `node` table; part of composite PK |
| `revision_id` | "foreign key" into `node_revision` table |
| `langcode` | "en" or "es"; part of composite PK |
| `delta` | integer for position of section in summary; part of composite PK |
| `field_summary_sections_target_id` | "foreign key" into `paragraphs_item` table |
| `field_summary_sections_target_revision_id` | "foreign key" into `paragraphs_item_revision` table |

### `paragraph__field_pdq_section_html`

The actual HTML content for a PDQ summary section. This is one of the two tables which take up most of the space in the database, the other being the `paragraph_revision__field_pdq_section_html` table, which has an identical structure.

#### Columns

| Name | Description |
| :-- | :-- |
| `bundle` | "pdq_summary_section" |
| `deleted` | 0\|1 (Boolean flag); part of composite primary key (always 0) |
| `entity_id` | "foreign key" into `paragraphs_item` table; part of composite PK |
| `revision_id` | "foreign key" into `paragraphs_item_revision` table (current revision) |
| `langcode` | "en" or "es"; part of composite PK |
| `delta` | always 0; part of composite PK |
| `field_pdq_section_html_value` | payload for the table |
| `field_pdq_section_html_format` | 'raw_html' |

### Paragraph Field Tables
- `paragraph__field_pdq_section_html`
- `paragraph__field_pdq_section_id`
- `paragraph__field_pdq_section_title`
- `paragraph__field_pubmed_id`

### Paragraph Revision Field Tables
- `paragraph_revision__field_pdq_section_html`
- `paragraph_revision__field_pdq_section_id`
- `paragraph_revision__field_pdq_section_title`
- `paragraph_revision__field_pubmed_id`

### `paragraphs_item`

Separate entity type used for the PDQ summary sections (among other uses). Currently there are 100,160 rows for PDQ summary sections in this table. This table is to paragraph entities what the `node` table is to node entities.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | primary key for this table |
| `revision_id` | current revision of this `paragraphs_item` entity |
| `type` | for our documents, "pdq_summary_section" |
| `uuid` | unique universal ID string |
| `langcode` | mostly "en" for PDQ, but some (31) "es" (probably caused by load failures) |

#### `paragraphs_item_revision`

There are currently 100,908 rows in this table for PDQ summary sections, whereas there are only 100,160 rows in the `paragraphs_item` table for PDQ summary sections. Does that mean that some sections are being edited? When I examined the revisions for the paragraph whose entity ID is 7870721, and which has five different revisions, each of those revisions was linked to a different revision (sometimes more than one revision) of the node entity for the PDQ summary, and each of those paragraph revisions was created by the PDQ account. More to understand here, but no orphans. This table is to paragraph entities what the `node_revision` table is to node entities.


```sql
   SELECT entity_id AS "node ID",
         revision_id AS "node revision",
         field_summary_sections_target_id AS "paragraph ID",
         field_summary_sections_target_revision_id AS "paragraph revision"
    FROM node_revision__field_summary_sections
   WHERE field_summary_sections_target_revision_id IN (
         SELECT revision_id
           FROM paragraphs_item_revision_field_data
          WHERE id = 7870721);
```
```
+---------+---------------+--------------+--------------------+
| node ID | node revision | paragraph ID | paragraph revision |
+---------+---------------+--------------+--------------------+
|    2898 |        222146 |      7870721 |             945486 |
|    2898 |        222156 |      7870721 |             945486 |
|    2898 |        222651 |      7870721 |             945486 |
|    2898 |        222661 |      7870721 |             945486 |
|    2898 |        227646 |      7870721 |             971351 |
|    2898 |        227651 |      7870721 |             971391 |
|    2898 |        227656 |      7870721 |             971431 |
|    2898 |        227661 |      7870721 |             971431 |
|    2898 |        227666 |      7870721 |             971471 |
+---------+---------------+--------------+--------------------+
9 rows in set (0.00 sec)
```

[Edit] Did some further digging, and found that other accounts than the PDQ account have been creating revisions for PDQ summaries.

```sql
  SELECT COUNT(*) AS count, 
         langcode,
         revision_uid AS "user",
         from_unixtime(revision_timestamp) AS "revision timestamp",
         revision_log,
         revision_default AS "default"
    FROM node_revision
   WHERE nid = 2898
GROUP BY langcode, revision_uid, revision_timestamp, revision_log, revision_default
ORDER BY revision_timestamp;
```
```
+-------+----------+------+---------------------+-----------------------------------------------------------------+---------+
| count | langcode | user | revision timestamp  | revision_log                                                    | default |
+-------+----------+------+---------------------+-----------------------------------------------------------------+---------+
|     9 | en       |    0 | 2019-06-29 07:36:46 | NULL                                                            |       1 |
|     3 | en       |    0 | 2019-06-29 07:36:46 | NULL                                                            |       0 |
|    34 | en       |   76 | 2019-07-12 17:27:37 | NULL                                                            |       1 |
|    35 | en       |   76 | 2019-07-12 17:27:37 | NULL                                                            |       0 |
|     1 | en       |   71 | 2020-06-04 16:46:46 | Used the Moderation Sidebar to change the state to "Draft".     |       0 |
|     1 | en       |   71 | 2020-06-04 16:46:58 | NULL                                                            |       1 |
|     1 | en       |   71 | 2020-06-04 16:48:30 | Used the Moderation Sidebar to change the state to "Draft".     |       0 |
|     1 | en       |   71 | 2020-06-04 16:48:36 | NULL                                                            |       0 |
|     1 | en       |   71 | 2020-06-04 16:48:45 | Used the Moderation Sidebar to change the state to "Published". |       1 |
+-------+----------+------+---------------------+-----------------------------------------------------------------+---------+
9 rows in set (0.00 sec)
```

As can be seen from the user IDs in the query result, user 76 (a PM) and user 71 (an IA) have created quite a few revisions for this summary. This would account for the extra revisions of the paragraph entities.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into `paragraphs_item` table |
| `revision_id` | primary key for this table |
| `langcode` | mostly "en" for PDQ, but some (62) "es" |
| `revision_uid` | "foreign key" into the `users` table |
| `revision_default` | see notes above on this column in other tables |

### `paragraphs_item_field_data`

This table is to paragraph entities what the `node_field_data` table is to node entities.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into `paragraphs_item` table |
| `revision_id` | "foreign key" into `paragraphs_item_revision` table |
| `type` | "pdq_summary_section" for our documents (denormalized from the `paragraphs_item` table, it seems) |
| `langcode` | "en" or "es" |
| `uid` | "foreign key" into the `users` table |
| `status` | 1=published 0=draft |
| `created` | seconds since Unix epoch |
| `parent_id` | VARCHAR(255) (_sic!_) node ID of summary; couple hundred are NULL |
| `parent_type` | "node" (NULL for the ones with NULL `parent_id`) |
| `parent_field_name` | "field_summary_sections" for PDQ documents |
| `behavior_settings` | serialized array; always empty |
| `default_langcode` | 1 for English, 0 for Spanish |
| `revision_translation_affected` | see notes above on this column in other tables |

### `paragraphs_item_revision_field_data`

This table is to paragraph entities what the `node_field_revision` table is to node entities.

#### Columns

| Name | Description |
| :-- | :-- |
| `id` | "foreign key" into the `paragraphs_item` table |
| `revision_id` | "foreign key" into the `paragraphs_item_revision` table |
| `langcode` | "en" or "es" |
| `uid` | "foreign key" into the `users` table |
| `status` | 1=published 0=draft |
| `created` | seconds since Unix epoch |
| `behavior_settings` | serialized array; always empty |
| `default_langcode` | 1 for English, 0 for Spanish |
| `revision_translation_affected` | see notes above on this column in other tables |

## Example Summary

Node 1205 HP summary "Fatigue" (CDR62734); Spanish: "Fatiga" (CDR256627)
29 rows in the `node_revision` table (... WHERE nid = 1205)
424 rows in the `node_revision__field_summary_sections` table (... WHERE entity_id = 1205)
16 rows in the `node__field_summary_sections` table (8 for each language)

```sql
  SELECT SUBSTR(h.field_pdq_section_html_value, 1, 70) AS html
    FROM paragraph__field_pdq_section_html h
    JOIN node__field_summary_sections s
      ON s.field_summary_sections_target_id = h.entity_id
   WHERE s.entity_id = 1205
ORDER BY s.langcode, s.delta;
```
```
+------------------------------------------------------------------------+
| html                                                                   |
+------------------------------------------------------------------------+
| <div id="_section_1" class="pdq-sections"><div class="pdq-hp-patient-t |
| <div id="_section_7" class="pdq-sections"><p id="_8" tabindex="-1">Exc |
| <div id="_section_12" class="pdq-sections"><p id="_13" tabindex="-1">A |
| <div id="_section_35" class="pdq-sections"><p id="_36" tabindex="-1">A |
| <div id="_section_83" class="pdq-sections"><p id="_84" tabindex="-1">M |
| <div id="_section_104" class="pdq-sections"><p id="_105" tabindex="-1" |
| <div id="_section_125" class="pdq-sections"><p id="_135" tabindex="-1" |
| <div id="_section_AboutThis_1" class="pdq-sections"><section id="_Abou |
| <div id="_section_1" class="pdq-sections"><div class="pdq-hp-patient-t |
| <div id="_section_7" class="pdq-sections"><p id="_8" tabindex="-1">Sal |
| <div id="_section_12" class="pdq-sections"><p id="_13" tabindex="-1">A |
| <div id="_section_35" class="pdq-sections"><p id="_36" tabindex="-1">L |
| <div id="_section_78" class="pdq-sections"><p id="_79" tabindex="-1">G |
| <div id="_section_114" class="pdq-sections"><p id="_115" tabindex="-1" |
| <div id="_section_140" class="pdq-sections"><p id="_210" tabindex="-1" |
| <div id="_section_AboutThis_1" class="pdq-sections"><section id="_Abou |
+------------------------------------------------------------------------+
16 rows in set (0.00 sec)
```

### Revision History

This is the revision history for the "Fatigue" summary and its Spanish translation. Times are all UTC.

Queries to extract the revision information look like this:

```sql
  SELECT vid,
         langcode as la,
         status as p,
         title,
         from_unixtime(changed) as changed,
         uid as u,
         revision_translation_affected as rta
    FROM node_field_revision
   WHERE nid = 1205
ORDER BY vid, langcode;

SELECT langcode,
       field_summary_sections_target_id pid,
       field_summary_sections_target_revision_id rid
  FROM node_revision__field_summary_sections
 WHERE revision_id = 237976
   AND delta = 0;

SELECT FROM_UNIXTIME(created)
  FROM paragraphs_item_field_data
 WHERE id = 7841111;
```

#### Revision 31, created at 2019-06-29 07:36:46

A stub is created in order to preserve the Percussion content ID of 1205 as the node number in Drupal. The CDR ID field and title are saved, so the PDQ loader can find the correct node, but the page data is not saved. Only a single row is created in the `node_field_revision` table, for the English original for the summary (CDR62734, "Fatigue"). The account used to save the revision is user 0. The status flag is 0 (unpublished).

#### Revision 2756, created at 2019-06-29 07:36:46

A second revision is immediately created for the Spanish translation of the summary (CDR256627, "Fatiga"), also by user 0. Two rows are created for the revision in the `node_field_revision` table, one for the original English ("en") and a second for the Spanish translation ("es"). The row for the Spanish translation has the `revision_translation_affected` column set to 1, and the other row (English) has NULL for that column. The `status` column is 0 (unpublished) for both rows.

#### Revision 33391, created at 2019-06-29 16:43:31

This revision is created when the PDQ loader pushes the English summary to the CMS as a draft revision. A row is created for English summary, with the `revision_translation_affected` column set to 1, the user set to the PDQ account, and the `changed` column set to the time when the summary was pushed. Rows are created in the field tables for the actual English summary data, including the paragraph rows for the summary sections' HTML. Paragraph 7389761, revision 54536 is the entity for the first summary section of this English summary. A second row is created in the `node_field_revision` table for the Spanish translation, copying the `changed` and `uid` columns, and storing NULL for the `revision_translation_affected` column. At this point, Drupal still has no HTML data for the Spanish translation of the summary, and the `status` flag is 0 (unpublished) for both rows of the `node_field_revision` table for this revision.

#### Revision 37001, created at 2019-06-29 17:01:01

A little over a quarter of an hour later the Spanish translation of the summary is pushed as a draft. This time the `changed` column reflects the time when the revision is created in the "es" row, while the "en" row copies the value from the previous revision for the `changed` column. Both rows now link to the PDQ account. The "es" row has `revision_translation_affected` set to 1, and the "en" row has NULL for that column. Paragraph entities are created for the Spanish summary sections' HTML, with the first summary section in paragraph entity 7406246, revision 71021. The English summary uses the same paragraph entities which were created for the previous revision, so no additional copies of the English HTML are made. The `status` column is still 0 (unpublished) for both of the revision's rows. So at this point we have four revisions for the summary, with seven rows in `node_field_revision`, but neither language for the summary has been published yet.

#### Revision 38606, created at 2019-06-29 17:10:29

After another 10 minutes a revision is created to mark the English summary as published. The English row for this revision has the `revision_translation_affected` column set to 1 and the `changed` column set to the current date/time, while the Spanish row for the revision has NULL for `revision_translation_affected` and the `changed` value from the previous revision. The English row has the `status` column set to 1 (published) and the Spanish row has 0 (unpublished).

#### Revision 42216, created at 2019-06-29 12:12:39

A couple of minutes later the Spanish translation is published. Only the Spanish row gets the current date/time in the `changed` column and a 1 in `revision_translation_affected`. Both rows have 1 (published) in the `status` column. So now the initial push for this summary is complete, and both the English summary and its Spanish translation are available on the web site.

#### Revision 48176, created at 2019-07-12 13:59:58

Two weeks later both the English summary and its Spanish translation were pushed fresh. This revision created a new draft for the English summary, with new entities for the summary sections (first English summary section in paragraph 7427206 revision 113161), preserving the values (including the "published" flag) for the Spanish summary, which used the same paragraph entities created in revision 37001.

#### Revision 51791, created at 2019-07-12 14:20:41

This is the revision creating the new draft for the Spanish translation of the summary. The revision's Spanish row has the `status` set to 0 (unpublished), with the new date/time stamp. New entities are created for the Spanish summary section HTML (first section in paragraph 7443691 revision 129646). The row for the English summary does not represent the values from the previous revision, however, but instead reflects the last published revision of the English summary. So the `status` flag for the English row is set to 1 (published), the `changed` date is from revision 38606, and the English summary section entities are the ones created by that revision.

#### Revision 53401, created at or after 2019-07-12 14:20:41

Duplicate of the previous revision, created during an attempt to resolve failures moving PDQ summaries from draft to published, which was caused by a problem in the entity query API, which was ignoring the language condition and giving us back the same revision ID for both languages, so the English revision never got set to published when the Spanish translation of the summary was in the same job. It's possible (and likely, I think) that the revision was actually created after 14:20, but I don't really have any way of knowing for sure because of the Drupal bug which fails to set the correct value in `node_revision.revision_timestamp` (see notes on that table above). So the best we can do for the time the revision is created is to use the latest value for the `changed` column of the `node_field_revision` table. That approach works reliably in normal circumstances, but because this revision was created as a duplicate of the previous revision and neither the English nor the Spanish summary was changed for this revision, what we have is a time at or after which this revision was created. The Spanish row is still pointing to the new draft, and the English row reflects the last published revision for the English summary.

#### Revision 57011, created 2019-07-12 14:33:48

This revision is created to publish the draft of the Spanish summary created in revision 51791. So both rows have the `status` column set to 1 (published), but while the revision uses the newest data for the Spanish summary, the revision uses the data for the English draft created by the original PDQ push back on June 29, and the English draft created by revision 48176 is never published.

#### Revision 66726, created 2019-08-01 22:47:31

This revision creates a new English draft in response to CDR push publishing job 17394. The Spanish row carries forward the data published by the previous revision, and new paragraph entities (starting with paragraph 7468361 revision 197026) are created for the new English draft. The status for "en" is 0 and for "es is 1.

#### Revision 70336, created 2019-08-01 23:09:21

The same CDR publishing job also included the Spanish translation of the summary, and this revision creates its new draft. Both rows reflect the newest drafts, with new paragraphs for the Spanish draft, starting with paragraph 7484901 revision 213556.

#### Revision 71941, created at or after 2019-08-01 23:09:21

This revision publishes the new English draft. There are a couple of anomalies in this revision that I can't explain. For one thing, although as far as I can tell the Spanish translation for the revision is unchanged, the `revision_translation_affected` column has 1 for both rows of `node_field_revision` for this revision. I don't know why it's set for the Spanish. Also, the `changed` column's value for the English row is the same as it was revision 66726, where the English draft was created, even though the status value when from unpublished to published. There are so many things about Drupal I don't understand. So once again we can only estimate when this revision was actually created. No new paragraph entities created for this revision, as expected.

#### Revision 75551, created at 2019-08-01 23:22:43

This revision publishes the new Spanish draft. The values in the two rows behave more in line with the patterns we have seen above. Only the Spanish row has the `revision_translation_affected` flag turned on, and the `changed` value for that row reflects the actual time the status value for that row was flipped to published. No new paragraph entities created for this revision, as expected. Both rows reflect the latest published values for the English and Spanish summaries.

#### Revision 183351, created 2020-04-13 22:23:04

A new draft is created for the English summary. Spanish unchanged. First new English summary section is paragraph 7743486 revision 772026. This was part of a customized script to push of all of the PDQ summaries to resolve problems with Akamai's cache, caused by a bug in the purge module.

#### Revision 185801, created at 2020-04-13 23:39:00

Because the script to fix the Akamai cache problems kept failing (the servers couldn't keep up), the draft created by the previous revision was never published, and this revision created a new draft for the English summary, with summary sections starting at paragraph 7757426 revision 785966. Spanish unchanged. The most puzzling thing about this revision is that even though it's got fresh data fields, the `changed` column for the English row didn't get a new value. However, because this was a new draft, it was possible to find out when the revision was created by dipping down into the paragraph entities created for the draft's summary sections, as those entities track their creation time separately.

#### Revision 186841, created at 2020-04-14 00:27:00

Third draft for the English summary created by the custom script. As with the previous revision, the creation time had to be determined by looking at its new paragraph entities, as the `changed` value for the English row was from a couple of revisions back. The English summary sections for this revision start with paragraph 7765966 revision 794506.

#### Revision 187341, created at or after 2020-04-14 00:27:00

This revision publishes the draft created by the previous revision. No new paragraph entities. Again, since the `changed` column for the English row is from a previous revision, the creation time for this revision can't be determined precisely.

#### Revision 188256, created 2020-04-14 00:44:20

New draft for the Spanish translation summary. New summary sections starting with paragraph 7773446 revision 801986. Still part of the Akamai cache cleanup.

#### Revision 188756, created at or after 2020-04-14 00:44:20

Publication of the new Spanish draft. Creation date estimated, as the `changed` column for the Spanish node_field_revision row was copied from the previous revision, even though the status column changed.

#### Revision 207121, created at 2020-05-11 18:40:05

New English draft created, with the first summary section in paragraph 7822816, revision 880096.

#### Revision 207331, created at or after 2020-05-11 18:40:05

New English draft published. Creation date for revision estimated.

#### Revision 211176, created 2020-05-11 19:34:17

New Spanish draft created, with the first summary section in paragraph 7839496, revision 896826.

#### Revision 211476, created 2020-05-11 19:45:51

Another new Spanish draft created, with the first summary section in paragraph 7841111, revision 898441. Revision creation time take from paragraph entities, as the Spanish row's `changed` date was copied from a previous revision, even though new data fields were created.

#### Revision 211626, created at or after 2020-05-11 19:45:51

Latest Spanish draft published. No new data. Revision creation time estimated.

#### Revision 237801, created at 2020-07-03 20:45:57

New English draft created, with the first new summary section in paragraph 7892906, revision 1036081.

#### Revision 237861, created at 2020-07-03 20:46:37

New Spanish draft created, with the first new summary section in paragraph 7893381, revision 1036556. This is another puzzling case in which both rows have the `revision_translation_affected` flag turned on, even though I see no evidence of any change for the English summary since the previous revision.

#### Revision 237916, created at or after 2020-07-03 20:46:37

New English draft published. Creation date for revision estimated.

#### Revision 237976, created at 2020-07-03 20:47:16

New Spanish draft published. Again, odd that the Spanish row for this revision gets the right `changed` value to reflect the change of the `status` flag, when that didn't happen in the previous revision for the newly published English draft's row.

## Possible Pruning Approach

As of July 13, 2020, revision 237976 has the latest published data for the English and Spanish summaries represented by this Drupal node, and 237976 is the value of the vid column in this node's row in the node table. One possible approach to pruning the PDQ revisions might be to have a sweep which would periodically examine each Drupal node used for PDQ summary documents and if the latest published revision has reached a specified age (for example, one month), drop all of the other revisions. Of course, we would need to test very thoroughly to make sure Drupal does the right thing, instead of something silly like saying "these paragraphs are connected with node revisions being deleted, so we can drop the paragraph entities, too," ignoring the fact that some of the paragraph entities are also associated with node revisions being retained.

Other (more subtle) approaches might be trickier to implement and possibly more dangerous. For example, trying to retain the "last N published revisions" for each PDQ node would require a deep understanding of how revisions for languages published at significantly different times interact with each other.

## Checks For Orphan Rows

No orphaned pdq_section_html fields (all of these checks are needed because Drupal doesn't use referential integrity for its "foreign keys"):

```sql
SELECT COUNT(*) AS orphans
  FROM paragraph__field_pdq_section_html
 WHERE bundle = 'pdq_summary_section'
   AND entity_id NOT IN (
       SELECT DISTINCT id
         FROM paragraphs_item
        WHERE type = 'pdq_summary_section')
```
```
+---------+
| orphans |
+---------+
|       0 |
+---------+
1 row in set (0.32 sec)
```

No orphaned paragraphs_item_revision_field_data rows:

```sql
SELECT COUNT(*) AS orphans
  FROM paragraphs_item_revision_field_data
 WHERE id NOT IN (SELECT DISTINCT id FROM paragraphs_item);
```
```
+---------+
| orphans |
+---------+
|       0 |
+---------+
1 row in set (0.15 sec)

No orphaned paragraphs_item_revision rows:

```sql
         SELECT COUNT(*) AS count
           FROM paragraphs_item_revision r
           JOIN paragraphs_item i
             ON i.id = r.id
LEFT OUTER JOIN node__field_summary_sections s
             ON s.field_summary_sections_target_id = r.id
            AND s.field_summary_sections_target_revision_id = r.revision_id
          WHERE i.type = 'pdq_summary_section'
            AND r.revision_id IS NULL;
```
```
+-------+
| count |
+-------+
|     0 |
+-------+
1 row in set (0.00 sec)
```

No paragraph items without a type:

```sql
  SELECT COUNT(*) AS count, i.type
    FROM paragraphs_item i
    JOIN paragraphs_item_revision_field_data d
      ON d.id = i.id
GROUP BY i.type;
```
```
+--------+---------------------------------+
| count  | type                            |
+--------+---------------------------------+
|  24761 | body_section                    |
|   1496 | cgov_card_external              |
|  10049 | cgov_card_internal              |
|   3157 | cgov_card_raw_html              |
|  13816 | cgov_citation                   |
|    480 | cgov_column_two                 |
|   7262 | cgov_content_block              |
|    593 | cgov_cthp_block_card            |
|    350 | cgov_cthp_feature_card_external |
|    110 | cgov_cthp_feature_card_internal |
|   2432 | cgov_cthp_guide_card            |
|    448 | cgov_cthp_overview_card         |
|    336 | cgov_cthp_research_card         |
|    105 | cgov_cthp_video_card            |
|    121 | cgov_dynamic_list               |
|   3597 | cgov_external_link              |
|   1802 | cgov_guide_row                  |
|   2318 | cgov_hero_banner                |
|  27821 | cgov_internal_link              |
|   2359 | cgov_list                       |
|    116 | cgov_media_link                 |
|   1870 | cgov_multimedia_row             |
|   2338 | cgov_primary_feature_row        |
|    635 | cgov_secondary_feature_row      |
|    254 | cgov_two_item_feature_row       |
| 100908 | pdq_summary_section             |
+--------+---------------------------------+
26 rows in set (0.21 sec)
```

No summary section paragraph fields without a PDQ summary node:

```sql
         SELECT COUNT(*) AS count
           FROM node_revision__field_summary_sections s
LEFT OUTER JOIN node_revision r
             ON r.nid = s.entity_id
            AND r.vid = s.revision_id
LEFT OUTER JOIN node n
             ON n.nid = r.vid
            AND n.type = 'pdq_cancer_information_summary'
          WHERE r.vid IS NULL;
```
```
+-------+
| count |
+-------+
|     0 |
+-------+
1 row in set (0.09 sec)
```

## Some Statistics (From July 2020)

```sql
SELECT COUNT(*) AS count FROM paragraph__field_pdq_section_html;
```
```
+--------+
| count  |
+--------+
| 100160 |
+--------+
1 row in set (0.02 sec)
```

```sql
SELECT SUM(LENGTH(field_pdq_section_html_value)) AS "byte count"
  FROM paragraph__field_pdq_section_html;
```
```
+------------+
| byte count |
+------------+
| 2407726693 |
+------------+
1 row in set (1 min 40.27 sec)
```

```sql
SELECT COUNT(*) AS count FROM paragraph_revision__field_pdq_section_html;
```
```
+--------+
| count  |
+--------+
| 100908 |
+--------+
1 row in set (0.02 sec)
```

```sql
SELECT SUM(LENGTH(field_pdq_section_html_value)) AS "byte count"
  FROM paragraph_revision__field_pdq_section_html;
```
```
+------------+
| byte count |
+------------+
| 2421745032 |
+------------+
1 row in set (1 min 53.79 sec)
```
