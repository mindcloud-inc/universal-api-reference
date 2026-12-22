# <img src="https://images.mindcloud.co/apps/icons/oneflow_1774300788631.jpeg" alt="Oneflow logo" width="28" height="28"> Oneflow: Universal API

Create, send, sign, and manage contracts with Oneflow

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneflow/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oneflow.com
- **Vendor API docs:** https://developer.oneflow.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Access Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Link](actions/create-access-link.md) | create | Creates an access link in Oneflow. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Oneflow. |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact details from Oneflow. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Oneflow. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Oneflow. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract](actions/create-contract.md) | create | Creates a contract in Oneflow. |
| [Get Contract](actions/get-contract.md) | read | Retrieves contract details from Oneflow. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from Oneflow. |
| [Publish Contract](actions/publish-contract.md) | update | Publishes a contract in Oneflow. |
| [Update Contract](actions/update-contract.md) | update | Updates an existing contract in Oneflow. |

### Contract Create Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract Create Data](actions/get-contract-create-data.md) | read | Retrieves contract creation data from Oneflow. |

### Data Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Contract Data Fields](actions/list-contract-data-fields.md) | read | Retrieves contract data fields from Oneflow. |
| [Update Contract Data Field Value](actions/update-contract-data-field-value.md) | update | Updates a contract data field value in Oneflow. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract File](actions/get-contract-file.md) | read | Retrieves contract file details from Oneflow. |
| [List Contract Files](actions/list-contract-files.md) | read | Retrieves contract files from Oneflow. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Participant](actions/create-participant.md) | create | Creates a contract participant in Oneflow. |

### Party

| Action | Operation | Description |
| --- | --- | --- |
| [Create Party](actions/create-party.md) | create | Creates a contract party in Oneflow. |
| [List Parties](actions/list-parties.md) | read | Retrieves contract parties from Oneflow. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves template details from Oneflow. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Oneflow. |

### Template Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Type](actions/get-template-type.md) | read | Retrieves template type details from Oneflow. |
| [List Template Types](actions/list-template-types.md) | read | Retrieves template types from Oneflow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Oneflow. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Oneflow. |

