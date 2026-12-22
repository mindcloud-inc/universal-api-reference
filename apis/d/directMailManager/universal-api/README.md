# <img src="https://images.mindcloud.co/apps/icons/direct-mail-manager_1775248215714.png" alt="Direct Mail Manager logo" width="28" height="28"> Direct Mail Manager: Universal API

Direct Mail Manager helps teams manage recipient data, mailing lists, segments, artwork, postcards, letters, and sender addresses for direct mail operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/directMailManager/latest
- **Category:** Marketing / Advertising
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://directmailmanager.com
- **Vendor API docs:** https://apidocs.directmailmanager.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mailing Lists](actions/list-mailing-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directMailManager/actions/list-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Address To Mailing List](actions/attach-address-to-mailing-list.md) | update |  |
| [Create Address](actions/create-address.md) | create |  |
| [Create Company Address](actions/create-company-address.md) | create |  |
| [Detach Address From Mailing List](actions/detach-address-from-mailing-list.md) | update |  |
| [Import Addresses](actions/import-addresses.md) | create |  |
| [List Addresses](actions/list-addresses.md) | read |  |
| [List Company Addresses](actions/list-company-addresses.md) | read |  |
| [List Mailing List Addresses](actions/list-mailing-list-addresses.md) | read |  |
| [List Segment Addresses](actions/list-segment-addresses.md) | read |  |
| [Retrieve Address](actions/retrieve-address.md) | read |  |
| [Suppress Address](actions/suppress-address.md) | update |  |
| [Unsuppress Address](actions/unsuppress-address.md) | update |  |
| [Update Address](actions/update-address.md) | update |  |

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing List](actions/create-mailing-list.md) | create |  |
| [Delete Mailing List](actions/delete-mailing-list.md) | delete |  |
| [Get Mailing List](actions/get-mailing-list.md) | read |  |
| [List Mailing Lists](actions/list-mailing-lists.md) | read |  |
| [Update Mailing List](actions/update-mailing-list.md) | update |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Letter](actions/create-letter.md) | create |  |
| [Create Postcard](actions/create-postcard.md) | create |  |
| [List Letters](actions/list-letters.md) | read |  |
| [List Postcards](actions/list-postcards.md) | read |  |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create |  |
| [Get Segment](actions/get-segment.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |
| [Update Segment](actions/update-segment.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Get Custom Field](actions/get-custom-field.md) | read |  |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |
| [Update Custom Field](actions/update-custom-field.md) | update |  |

