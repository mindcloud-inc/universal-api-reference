# Beebole: Create a Person

Creates a new person in Beebole.

```
POST https://connect.mindcloud.co/v2/universal/apps/beebole/actions/create-a-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beebole `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beebole/actions/create-a-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "person.name": "Ava Chen",
    "person.company.id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beebole/actions/create-a-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "person.name": "Ava Chen",
      "person.company.id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `person.name` | string | yes |  |
| `person.company.id` | number | yes |  |
| `person.email` | string | no |  |
| `person.invite` | boolean | no |  |
| `person.userGroup` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Beebole API returns.

## Native endpoint

Through the native Beebole API, this operation is `POST` (base URL `https://beebole-apps.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-a-person.md) for the provider-specific parameters and requirements.

