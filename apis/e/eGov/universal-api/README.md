# <img src="https://images.mindcloud.co/apps/icons/e-gov_1776359681571.png" alt="e-Gov logo" width="28" height="28"> e-Gov: Universal API

Search and inspect public e-Gov dataset metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eGov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://data.e-gov.go.jp/data
- **Vendor API docs:** https://data.e-gov.go.jp/data/api_guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Autocomplete Datasets](actions/autocomplete-datasets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/autocomplete-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "交通"
  }
}'
```

## Actions (30)

### Action Help

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Help](actions/get-action-help.md) | read | Retrieves API action help from e-Gov. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Activity](actions/list-dataset-activity.md) | read | Retrieves a dataset's activity stream from e-Gov. |
| [List Group Activity](actions/list-group-activity.md) | read | Retrieves a group's activity stream from e-Gov. |
| [List Organization Activity](actions/list-organization-activity.md) | read | Retrieves an organization's activity stream from e-Gov. |
| [List Recently Changed Dataset Activity](actions/list-recently-changed-dataset-activity.md) | read | Retrieves recently changed dataset activity from e-Gov. |
| [List User Activity](actions/list-user-activity.md) | read | Retrieves user activity from e-Gov. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset and its resources from e-Gov. |
| [List Datasets With Resources](actions/list-datasets-with-resources.md) | read | Retrieves datasets with resources from e-Gov. |
| [List Group Datasets](actions/list-group-datasets.md) | read | Retrieves datasets in a group from e-Gov. |
| [Search Datasets](actions/search-datasets.md) | read | Finds datasets in e-Gov by search criteria. |

### Dataset Name

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Names](actions/list-dataset-names.md) | read | Retrieves dataset names from e-Gov. |

### Dataset Relationship

| Action | Operation | Description |
| --- | --- | --- |
| [List Dataset Relationships](actions/list-dataset-relationships.md) | read | Retrieves a dataset's relationships from e-Gov. |

### Dataset Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Datasets](actions/autocomplete-datasets.md) | read | Finds datasets in e-Gov by partial name. |

### Format

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Formats](actions/autocomplete-formats.md) | read | Finds resource formats in e-Gov by partial name. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from e-Gov. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from e-Gov. |

### Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Members](actions/list-group-members.md) | read | Retrieves group members from e-Gov. |

### Group Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Groups](actions/autocomplete-groups.md) | read | Finds groups in e-Gov by partial name. |

### License

| Action | Operation | Description |
| --- | --- | --- |
| [List Licenses](actions/list-licenses.md) | read | Retrieves dataset licenses from e-Gov. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from e-Gov. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from e-Gov. |

### Organization Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Organizations](actions/autocomplete-organizations.md) | read | Finds organizations in e-Gov by partial name. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves resource metadata from e-Gov. |
| [Search Resources](actions/search-resources.md) | read | Finds resources in e-Gov by search criteria. |

### Site Readability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Site Readability](actions/check-site-readability.md) | read | Checks whether the e-Gov site is readable. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Status](actions/get-site-status.md) | read | Retrieves site status from e-Gov. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag Details](actions/get-tag-details.md) | read | Retrieves a tag and its datasets from e-Gov. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from e-Gov. |
| [Search Tags](actions/search-tags.md) | read | Finds tags in e-Gov by name. |

### Vocabulary

| Action | Operation | Description |
| --- | --- | --- |
| [List Tag Vocabularies](actions/list-tag-vocabularies.md) | read | Retrieves tag vocabularies from e-Gov. |

