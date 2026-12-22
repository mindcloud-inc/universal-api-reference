# <img src="https://images.mindcloud.co/apps/icons/testfuse_1775666000398.jpeg" alt="Testfuse logo" width="28" height="28"> Testfuse: Universal API

AI-powered pre-employment assessment platform for creating assessment specs, managing assessments, and inviting candidates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/testfuse/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://testfuse.com
- **Vendor API docs:** https://api.testfuse.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assessment Specs](actions/list-assessment-specs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testfuse/actions/list-assessment-specs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Assessment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assessment Specs](actions/list-assessment-specs.md) | read | Retrieves assessment specs available in Testfuse. |
| [List Assessments](actions/list-assessments.md) | read | Retrieves assessments from Testfuse by assessment spec. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Candidates](actions/invite-candidates.md) | create | Invites candidates to a Testfuse assessment spec. |

