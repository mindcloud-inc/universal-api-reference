# Autotask: List Opportunities



```
POST https://connect.mindcloud.co/v2/universal/apps/autotask/actions/list-opportunities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autotask `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autotask/actions/list-opportunities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters[]": [
      {}
    ],
    "filters[].field": "title",
    "filters[].operator": "beginsWith",
    "filters[].valueType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autotask/actions/list-opportunities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters[]": [{}],
      "filters[].field": "title",
      "filters[].operator": "beginsWith",
      "filters[].valueType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters[]` | array<object> | yes | Build one or more Autotask filter conditions. Conditions are combined with AND. |
| `filters[].field` | string | yes | Autotask entity field name to filter, such as id or companyName. Example: `title`. |
| `filters[].operator` | list<string> | yes | Comparison operator applied between the field and value. One of: `beginsWith`, `contains`, `endsWith`, `eq`, `exist`, `gt`, `gte`, `in`, `lt`, `lte`, `notExist`, `notIn`, `noteq`. |
| `filters[].valueType` | list<string> | yes | How to encode the filter value. Dates and timestamps should use String with the Autotask-supported format. One of: `boolean`, `number`, `string`. Default: `string`. |
| `filters[].value` | string | no | Value for scalar operators. Leave empty for Exists, Does Not Exist, In, and Not In. Example: `Renewal`. |
| `filters[].list[]` | array<string> | no | Values for In or Not In operators. |
| `filters[].udf` | boolean | no | Enable when Field names an Autotask user-defined field. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "pageDetails": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Opportunity records returned by the query. |
| `pageDetails` | object | Autotask pagination details for the query result. |

## Native endpoint

Through the native Autotask API, this operation is `GET /Opportunities/query` (base URL `https://webservices14.autotask.net/ATServicesRest/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-opportunities.md) for the provider-specific parameters and requirements.

