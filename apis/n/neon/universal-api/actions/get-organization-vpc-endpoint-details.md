# Neon: Retrieve VPC endpoint details

Retrieves VPC endpoint details from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-vpc-endpoint-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-vpc-endpoint-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "org_id": "string",
    "region_id": "string",
    "vpc_endpoint_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization-vpc-endpoint-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "org_id": "string",
      "region_id": "string",
      "vpc_endpoint_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `org_id` | string | yes | Neon API parameter org_id |
| `region_id` | string | yes | Neon API parameter region_id |
| `vpc_endpoint_id` | string | yes | Neon API parameter vpc_endpoint_id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "example_restricted_projects": [
        "string"
      ],
      "label": "string",
      "num_restricted_projects": 1,
      "state": "string",
      "vpc_endpoint_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `example_restricted_projects` | array<string> |  |
| `label` | string |  |
| `num_restricted_projects` | number |  |
| `state` | string |  |
| `vpc_endpoint_id` | string |  |

## Native endpoint

Through the native Neon API, this operation is `GET /organizations/:org_id/vpc/region/:region_id/vpc_endpoints/:vpc_endpoint_id` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-vpc-endpoint-details.md) for the provider-specific parameters and requirements.

