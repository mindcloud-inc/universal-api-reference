# SonarQube Universal API Examples

These examples use the MindCloud API key and SonarQube connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate Authentication

Retrieves SonarQube authentication validation results.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/validate-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/validate-authentication/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "valid": true
    }
  ],
  "meta": {}
}
```

See the full [Validate Authentication action reference](actions/validate-authentication.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sonarQube/latest/actions/validate-authentication).

## Activate Quality Profile Rule

Updates a quality profile rule in SonarQube.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/activate-quality-profile-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/activate-quality-profile-rule/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "response": {},
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Activate Quality Profile Rule action reference](actions/activate-quality-profile-rule.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sonarQube/latest/actions/activate-quality-profile-rule).
