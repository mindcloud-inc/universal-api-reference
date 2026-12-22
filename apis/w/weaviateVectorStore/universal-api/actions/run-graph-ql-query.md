# Weaviate Vector Store: Run GraphQL Query

Runs a GraphQL query in Weaviate.

```
POST https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/run-graph-ql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weaviate Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/run-graph-ql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/run-graph-ql-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "Get": {
          "WizardSource20260410A": [
            {
              "status": "string",
              "targetRef": [
                {
                  "title": "string"
                }
              ],
              "title": "string"
            }
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.Get.WizardSource20260410A[].status` | string |  |
| `data.Get.WizardSource20260410A[].targetRef[].title` | string |  |
| `data.Get.WizardSource20260410A[].title` | string |  |

## Native endpoint

Through the native Weaviate Vector Store API, this operation is `POST /v1/graphql` (base URL `https://tl3apaxxsoiuwhpnsdv19a.c0.us-west3.gcp.weaviate.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-graph-ql-query.md) for the provider-specific parameters and requirements.

