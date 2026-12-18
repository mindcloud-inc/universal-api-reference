# Acumatica: Get Entity Schema

Get a specific Entity schema from the 'Default' Acumatica Endpoint.

```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/entity-schema
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/entity-schema?connectionId=$CONNECTION_ID&entity=string&endpointVersion=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "entity": "string",
  "endpointVersion": "string"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/entity-schema?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entity` | string<string> | yes | Enter the exact top-level entity name in the selected version of the Default REST endpoint, such as Employee or Opportunity. |
| `endpointVersion` | list<string> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Acumatica API returns.

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/Default/:endpointVersion/:entity/$adHocSchema` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/entity-schema.md) for the provider-specific parameters and requirements.

