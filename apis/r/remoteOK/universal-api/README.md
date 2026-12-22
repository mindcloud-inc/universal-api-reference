# <img src="https://images.mindcloud.co/apps/icons/remote-ok_1777046264340.png" alt="Remote OK logo" width="28" height="28"> Remote OK: Universal API

Remote OK: List public remote job postings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/remoteOK/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://remoteok.com
- **Vendor API docs:** https://remoteok.com/json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Remote Jobs](actions/list-remote-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remoteOK/actions/list-remote-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Remote Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Remote Jobs](actions/list-remote-jobs.md) | read | Retrieves remote job postings from Remote OK. |

