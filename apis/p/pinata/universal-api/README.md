# <img src="https://images.mindcloud.co/apps/icons/pinata_1774987988806.png" alt="Pinata logo" width="28" height="28"> Pinata: Universal API

Upload, manage, and serve IPFS files and gateways

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinata/latest
- **Category:** Content & Files / Storage
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pinata.cloud
- **Vendor API docs:** https://docs.pinata.cloud/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authentication](actions/test-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinata/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Auth

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read | Retrieves the current authentication status from Pinata. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File by ID](actions/delete-file-by-id.md) | delete | Deletes an existing file from Pinata by ID. |
| [Get File by ID](actions/get-file-by-id.md) | read | Retrieves a file from Pinata by ID. |
| [List Files](actions/list-files.md) | read | Retrieves files from Pinata for a selected network. |
| [Pin by CID](actions/pin-by-cid.md) | create | Creates a new pin request in Pinata by CID. |
| [Pin JSON](actions/pin-json.md) | create | Creates a new pinned JSON object in Pinata. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Pinata. |

### Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gateway](actions/create-gateway.md) | create | Creates a new gateway in Pinata. |
| [Delete Gateway](actions/delete-gateway.md) | delete | Deletes an existing gateway from Pinata. |
| [Get Gateway Details](actions/get-gateway-details.md) | read | Retrieves gateway details from Pinata. |
| [List Gateways](actions/list-gateways.md) | read | Retrieves gateways from Pinata for the current account. |

### Gateway Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Interval Gateway Analytics](actions/get-time-interval-gateway-analytics.md) | read | Retrieves time-interval gateway analytics from Pinata. |
| [Get Top Gateway Analytics](actions/get-top-gateway-analytics.md) | read | Retrieves top gateway analytics from Pinata. |

### Gateway Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gateway Domain Availability](actions/get-gateway-domain-availability.md) | read | Retrieves gateway domain availability from Pinata. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add File To Group](actions/add-file-to-group.md) | update | Updates a Pinata group by adding a file. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Pinata. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Pinata. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Pinata by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Pinata for a selected network. |
| [Remove File From Group](actions/remove-file-from-group.md) | delete | Deletes a file from a Pinata group. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Pinata. |

### Pin Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Pin Request](actions/cancel-pin-request.md) | delete | Deletes an existing pin request from Pinata. |
| [Search Pin Requests](actions/search-pin-requests.md) | read | Finds matching pin requests in Pinata. |

### Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature to CID](actions/add-signature-to-cid.md) | create | Creates a new CID signature in Pinata. |
| [Get Signature for a CID](actions/get-signature-for-a-cid.md) | read | Retrieves a CID signature from Pinata. |
| [Remove Signature from CID](actions/remove-signature-from-cid.md) | delete | Deletes an existing CID signature from Pinata. |

### Swap

| Action | Operation | Description |
| --- | --- | --- |
| [Add Swap](actions/add-swap.md) | update | Updates a CID swap mapping in Pinata. |
| [Get Swap History](actions/get-swap-history.md) | read | Retrieves CID swap history from Pinata. |
| [Remove Swap](actions/remove-swap.md) | delete | Deletes an existing CID swap from Pinata. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Usage](actions/get-data-usage.md) | read | Retrieves pinned data usage from Pinata. |

