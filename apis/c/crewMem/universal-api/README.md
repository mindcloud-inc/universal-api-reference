# <img src="https://images.mindcloud.co/apps/icons/crew-mem_1774960797563.png" alt="CrewMem logo" width="28" height="28"> CrewMem: Universal API

Manage teams, members, and AI team memories.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/crewMem/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crewmem.com
- **Vendor API docs:** https://crewmem.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Memory Jobs](actions/list-memory-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crewMem/actions/list-memory-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (10)

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create |  |
| [Delete Member](actions/delete-member.md) | delete |  |

### Memory

| Action | Operation | Description |
| --- | --- | --- |
| [Add Memory](actions/add-memory.md) | create |  |
| [Create Memory](actions/create-memory.md) | create |  |

### Memory Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Memory Job](actions/get-memory-job.md) | read |  |
| [List Memory Jobs](actions/list-memory-jobs.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create |  |
| [Delete Team](actions/delete-team.md) | delete |  |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team Member](actions/create-team-member.md) | create |  |
| [Delete Team Member](actions/delete-team-member.md) | delete |  |

