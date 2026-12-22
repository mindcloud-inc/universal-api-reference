# Société.com: Get Officer Mandates

Retrieves officer mandates from Société.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-officer-mandates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Société.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-officer-mandates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-officer-mandates/run', {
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
| `directorId` | string | no | Officer id returned by Société.com autocomplete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "civilite": "string",
      "comandataires": [
        {}
      ],
      "mandats": [
        {}
      ],
      "nbcomandataires": 1,
      "nbmandats": 1,
      "nom": "string",
      "prenom": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `civilite` | string | Officer salutation returned by the mandate lookup. |
| `comandataires` | array<object> | Co-mandatory records returned by the API. |
| `mandats` | array<object> | Mandate records associated with the officer. |
| `nbcomandataires` | number | Number of co-mandatories returned by the API. |
| `nbmandats` | number | Number of mandates associated with the officer. |
| `nom` | string | Officer last name. |
| `prenom` | string | Officer first name. |

## Native endpoint

Through the native Société.com API, this operation is `GET /mandats/:dirid` (base URL `https://api.societe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-officer-mandates.md) for the provider-specific parameters and requirements.

