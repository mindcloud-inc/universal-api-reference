# <img src="https://www.usac.org/wp-includes/images/w-logo-blue-white-bg.png" alt="USAC logo" width="28" height="28"> USAC: Universal API

USAC Open Data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uSAC/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opendata.usac.org
- **Vendor API docs:** https://dev.socrata.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Datasets](actions/list-datasets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data](actions/get-data.md) | read |  |
| [Get Data Count](actions/get-data-count.md) | read |  |
| [List Dataset Categories](actions/list-dataset-categories.md) | read |  |
| [List Datasets](actions/list-datasets.md) | read |  |

