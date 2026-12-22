# <img src="https://images.mindcloud.co/apps/icons/eye-levelai_1775769371805.png" alt="EyeLevel.ai logo" width="28" height="28"> EyeLevel.ai: Universal API

Ingest documents, search knowledge, and build RAG applications

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eyeLevelai/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eyelevel.ai/
- **Vendor API docs:** https://docs.eyelevel.ai/documentation/fundamentals/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Customer](actions/get-customer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves account information from EyeLevel.ai. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Crawl Website](actions/crawl-website.md) | create | Crawls a website into EyeLevel.ai for ingestion. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from EyeLevel.ai. |
| [Lookup Documents](actions/lookup-documents.md) | read | Retrieves documents in EyeLevel.ai by process, bucket, or group. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bucket](actions/create-bucket.md) | create | Creates a new bucket in EyeLevel.ai. |
| [Delete Bucket](actions/delete-bucket.md) | delete | Deletes an existing bucket from EyeLevel.ai. |
| [Get Bucket](actions/get-bucket.md) | read | Retrieves a bucket from EyeLevel.ai. |
| [List Buckets](actions/list-buckets.md) | read | Retrieves buckets from EyeLevel.ai. |
| [Update Bucket](actions/update-bucket.md) | update | Updates an existing bucket in EyeLevel.ai. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bucket To Group](actions/add-bucket-to-group.md) | create | Adds a bucket to a group in EyeLevel.ai. |
| [Create Group](actions/create-group.md) | create | Creates a new group in EyeLevel.ai. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from EyeLevel.ai. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from EyeLevel.ai. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from EyeLevel.ai. |
| [Remove Bucket From Group](actions/remove-bucket-from-group.md) | delete | Removes a bucket from a group in EyeLevel.ai. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in EyeLevel.ai. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health Status](actions/get-health-status.md) | read | Retrieves a service health status from EyeLevel.ai. |
| [Get Processing Status](actions/get-processing-status.md) | read | Retrieves an ingest process status from EyeLevel.ai. |
| [List Health Statuses](actions/list-health-statuses.md) | read | Retrieves health statuses from EyeLevel.ai. |
| [List Ingest Processes](actions/list-ingest-processes.md) | read | Retrieves ingest processes from EyeLevel.ai. |

