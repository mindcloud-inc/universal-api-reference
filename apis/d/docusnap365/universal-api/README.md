# <img src="https://images.mindcloud.co/apps/icons/qye5c-cf_1781723678011.png" alt="Docusnap365 logo" width="28" height="28"> Docusnap365: Universal API

Access Docusnap365's IT inventory, infrastructure, and asset data through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docusnap365/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docusnap.com/en
- **Vendor API docs:** https://api-doc.docusnap.com/reference/first-steps

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Details](actions/get-data-details.md) | read |  |
| [List Data](actions/list-data.md) | read |  |
| [List Data By Type](actions/list-data-by-type.md) | read |  |

### Data Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Types](actions/list-data-types.md) | read |  |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/list-domains.md) | read |  |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Details](actions/get-network-details.md) | read |  |
| [List Networks](actions/list-networks.md) | read |  |
| [List Networks By Type](actions/list-networks-by-type.md) | read |  |

### Network Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Network Types](actions/list-network-types.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read |  |

### Platform

| Action | Operation | Description |
| --- | --- | --- |
| [List Platforms](actions/list-platforms.md) | read |  |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Details](actions/get-service-details.md) | read |  |
| [List Services](actions/list-services.md) | read |  |
| [List Services By Type](actions/list-services-by-type.md) | read |  |

### Service Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Types](actions/list-service-types.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read |  |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Details](actions/get-system-details.md) | read |  |
| [List Systems](actions/list-systems.md) | read |  |
| [List Systems By Type](actions/list-systems-by-type.md) | read |  |

### System Type

| Action | Operation | Description |
| --- | --- | --- |
| [List System Types](actions/list-system-types.md) | read |  |

