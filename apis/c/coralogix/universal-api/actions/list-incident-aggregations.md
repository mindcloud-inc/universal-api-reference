# Coralogix: List Incident Aggregations



```
POST https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-incident-aggregations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coralogix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-incident-aggregations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-incident-aggregations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional filter query parameter supported by the Coralogix OpenAPI endpoint. |
| `groupBys` | string | no | Optional group_bys query parameter supported by the Coralogix OpenAPI endpoint. |
| `pagination` | string | no | Optional pagination query parameter supported by the Coralogix OpenAPI endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "incidentAggs": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `incidentAggs` | array<object> | incidentAggs returned by Coralogix. |
| `pagination` | object | pagination returned by Coralogix. |

## Native endpoint

Through the native Coralogix API, this operation is `GET /incidents/incidents/v1/aggregations` (base URL `https://api.eu2.coralogix.com/mgmt/openapi/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-incident-aggregations.md) for the provider-specific parameters and requirements.

