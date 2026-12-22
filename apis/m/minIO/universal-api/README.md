# <img src="https://images.mindcloud.co/apps/icons/min-io_1776187419465.png" alt="MinIO logo" width="28" height="28"> MinIO: Universal API

S3-compatible object storage for buckets and objects backed by MinIO AIStor and MinIO-compatible deployments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/minIO/latest
- **Category:** Content & Files / Storage
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://min.io/
- **Vendor API docs:** https://docs.min.io/community/minio-object-store/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Buckets](actions/list-buckets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minIO/actions/list-buckets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Object](actions/copy-object.md) | create |  |
| [Delete Object](actions/delete-object.md) | delete |  |
| [Delete Object Tagging](actions/delete-object-tagging.md) | delete |  |
| [Delete Objects](actions/delete-objects.md) | delete |  |
| [Get Object](actions/get-object.md) | read |  |
| [Get Object Attributes](actions/get-object-attributes.md) | read |  |
| [Get Object Tagging](actions/get-object-tagging.md) | read |  |
| [List Object Versions](actions/list-object-versions.md) | read |  |
| [List Objects](actions/list-objects.md) | read |  |
| [List Objects V2](actions/list-objects-v2.md) | read |  |
| [Put Object](actions/put-object.md) | create |  |
| [Put Object Tagging](actions/put-object-tagging.md) | update |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bucket](actions/create-bucket.md) | create |  |
| [Delete Bucket](actions/delete-bucket.md) | delete |  |
| [Delete Bucket CORS](actions/delete-bucket-cors.md) | delete |  |
| [Delete Bucket Lifecycle](actions/delete-bucket-lifecycle.md) | delete |  |
| [Delete Bucket Policy](actions/delete-bucket-policy.md) | delete |  |
| [Delete Bucket Tagging](actions/delete-bucket-tagging.md) | delete |  |
| [Get Bucket Encryption](actions/get-bucket-encryption.md) | read |  |
| [Get Bucket Lifecycle Configuration](actions/get-bucket-lifecycle-configuration.md) | read |  |
| [Get Bucket Location](actions/get-bucket-location.md) | read |  |
| [Get Bucket Policy](actions/get-bucket-policy.md) | read |  |
| [Get Bucket Tagging](actions/get-bucket-tagging.md) | read |  |
| [Get Bucket Versioning](actions/get-bucket-versioning.md) | read |  |
| [List Buckets](actions/list-buckets.md) | read |  |
| [Put Bucket CORS](actions/put-bucket-cors.md) | update |  |
| [Put Bucket Lifecycle Configuration](actions/put-bucket-lifecycle-configuration.md) | update |  |
| [Put Bucket Policy](actions/put-bucket-policy.md) | update |  |
| [Put Bucket Tagging](actions/put-bucket-tagging.md) | update |  |
| [Put Bucket Versioning](actions/put-bucket-versioning.md) | update |  |

