# <img src="https://images.mindcloud.co/apps/icons/p-bxyeastar_1776267520091.png" alt="PBX Yeastar logo" width="28" height="28"> PBX Yeastar: Universal API

Query and manage Yeastar P-Series Cloud PBX data through the PBX OpenAPI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pBXYeastar/latest
- **Category:** Support / Contact Center
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yeastar.com
- **Vendor API docs:** https://help.yeastar.com/en/p-series-cloud-edition/developer-guide/about-this-guide.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query PBX Information](actions/query-pbx-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pBXYeastar/actions/query-pbx-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Company Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Query Company Contact List](actions/query-company-contact-list.md) | read | Retrieves a list of company contacts from PBX Yeastar. |
| [Search Company Contacts](actions/search-company-contacts.md) | read | Finds company contacts in PBX Yeastar by search criteria. |

### Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Query Extension List](actions/query-extension-list.md) | read | Retrieves a list of extensions from PBX Yeastar. |
| [Search Extensions](actions/search-extensions.md) | read | Finds extensions in PBX Yeastar by search criteria. |

### Menu Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Menu Options](actions/get-menu-options.md) | read | Retrieves menu options from PBX Yeastar. |

### Pbx Capacity

| Action | Operation | Description |
| --- | --- | --- |
| [Query PBX Capacity](actions/query-pbx-capacity.md) | read | Retrieves PBX capacity details from PBX Yeastar. |

### Pbx Information

| Action | Operation | Description |
| --- | --- | --- |
| [Query PBX Information](actions/query-pbx-information.md) | read | Retrieves PBX information from PBX Yeastar. |

### Phonebook

| Action | Operation | Description |
| --- | --- | --- |
| [Query Phonebook](actions/query-phonebook.md) | read | Retrieves a phonebook from PBX Yeastar. |
| [Query Phonebook List](actions/query-phonebook-list.md) | read | Retrieves a list of phonebooks from PBX Yeastar. |
| [Search Phonebooks](actions/search-phonebooks.md) | read | Finds phonebooks in PBX Yeastar by search criteria. |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Query Queue List](actions/query-queue-list.md) | read | Retrieves a list of queues from PBX Yeastar. |
| [Search Queues](actions/search-queues.md) | read | Finds queues in PBX Yeastar by search criteria. |

### Trunk

| Action | Operation | Description |
| --- | --- | --- |
| [Query Trunk List](actions/query-trunk-list.md) | read | Retrieves a list of trunks from PBX Yeastar. |
| [Search Trunks](actions/search-trunks.md) | read | Finds trunks in PBX Yeastar by search criteria. |

