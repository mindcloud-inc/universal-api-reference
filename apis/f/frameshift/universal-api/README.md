# <img src="https://images.mindcloud.co/apps/icons/frameshift_1775498010308.png" alt="Frameshift logo" width="28" height="28"> Frameshift: Universal API

Analyze genomic data and manage Mosaic projects, samples, and variants

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/frameshift/latest
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://frameshift.io
- **Vendor API docs:** https://mosaic.frameshift.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Activity Types](actions/list-activity-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/list-activity-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Activities](actions/list-project-activities.md) | read | Retrieves a list of project activities from Frameshift. |

### Activity Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves a list of activity types from Frameshift. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment in a Frameshift conversation. |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Frameshift. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves detailed conversation information from Frameshift. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves a list of conversations from Frameshift. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Frameshift. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project File](actions/create-project-file.md) | create | Creates a project file in Frameshift. |
| [Create Sample](actions/create-sample.md) | create | Creates a new sample in Frameshift. |
| [Create Sample File](actions/create-sample-file.md) | create | Creates a sample file in Frameshift. |
| [Create Variant Filter](actions/create-variant-filter.md) | create | Creates a variant filter in Frameshift. |
| [Delete Sample](actions/delete-sample.md) | delete | Deletes an existing sample from Frameshift. |
| [Delete Variant Filter](actions/delete-variant-filter.md) | delete | Deletes an existing variant filter from Frameshift. |
| [Get Project File URL](actions/get-project-file-url.md) | read | Retrieves a project file URL from Frameshift. |
| [Get Sample](actions/get-sample.md) | read | Retrieves detailed sample information from Frameshift. |
| [Get Sample QC Stats](actions/get-sample-qc-stats.md) | read | Retrieves sample QC statistics from Frameshift. |
| [Get Variant](actions/get-variant.md) | read | Retrieves detailed variant information from Frameshift. |
| [Get Variant By Position](actions/get-variant-by-position.md) | read | Retrieves a variant from Frameshift by position. |
| [Get Variant Set](actions/get-variant-set.md) | read | Retrieves variant set details from Frameshift. |
| [Get Variant Watchlist](actions/get-variant-watchlist.md) | read | Retrieves the variant watchlist from Frameshift. |
| [Import Samples](actions/import-samples.md) | create | Imports samples into a Frameshift project. |
| [List All Sample Files](actions/list-all-sample-files.md) | read | Retrieves all sample files from Frameshift. |
| [List Project Files](actions/list-project-files.md) | read | Retrieves a list of project files from Frameshift. |
| [List Project Samples](actions/list-project-samples.md) | read | Retrieves a list of project samples from Frameshift. |
| [List Project Variants](actions/list-project-variants.md) | read | Retrieves a list of project variants from Frameshift. |
| [List Sample Files](actions/list-sample-files.md) | read | Retrieves a list of sample files from Frameshift. |
| [List Variant Filters](actions/list-variant-filters.md) | read | Retrieves a list of variant filters from Frameshift. |
| [List Variant Sets](actions/list-variant-sets.md) | read | Retrieves a list of variant sets from Frameshift. |
| [Search Variants By Region](actions/search-variants-by-region.md) | read | Finds variants in Frameshift by genomic region. |
| [Update Sample](actions/update-sample.md) | update | Updates an existing sample in Frameshift. |
| [Update Variant Filter](actions/update-variant-filter.md) | update | Updates an existing variant filter in Frameshift. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Frameshift. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Frameshift. |
| [Get Project](actions/get-project.md) | read | Retrieves detailed project information from Frameshift. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Frameshift. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Frameshift. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Frameshift. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves a list of project tasks from Frameshift. |
| [List Task Types](actions/list-task-types.md) | read | Retrieves a list of task types from Frameshift. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Frameshift. |

