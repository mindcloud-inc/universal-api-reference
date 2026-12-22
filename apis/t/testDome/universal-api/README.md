# <img src="https://images.mindcloud.co/apps/icons/test-dome_1774462027387.png" alt="TestDome logo" width="28" height="28"> TestDome: Universal API

Connect TestDome to manage screening tests, candidates, invitations, reports, and test settings from the TestDome API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/testDome/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.testdome.com
- **Vendor API docs:** https://api.testdome.com/openapi-ui/index/index.html?urls.primaryName=v3%20Docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Plan](actions/get-current-plan.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testDome/actions/get-current-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Plan](actions/get-current-plan.md) | read | Retrieves the current plan from TestDome. |

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Candidates](actions/archive-candidates.md) | update | Archives candidates in TestDome. |
| [Create Candidate Sharing URL](actions/create-candidate-sharing-url.md) | create | Creates a candidate sharing URL in TestDome. |
| [Create Test Candidates Share URL](actions/create-test-candidates-share-url.md) | create | Creates a share URL for test candidates in TestDome. |
| [Extend Test Candidate Deadline](actions/extend-test-candidate-deadline.md) | update | Extends test candidate deadlines in TestDome. |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves a candidate from TestDome. |
| [List Candidates](actions/list-candidates.md) | read | Retrieves candidates from TestDome. |
| [List Test Candidates](actions/list-test-candidates.md) | read | Retrieves test candidates from TestDome. |
| [Notify Test Candidates](actions/notify-test-candidates.md) | update | Notifies test candidates in TestDome. |
| [Unarchive Candidates](actions/unarchive-candidates.md) | update | Unarchives candidates in TestDome. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Candidate Invite](actions/cancel-candidate-invite.md) | update | Cancels a candidate invite in TestDome. |
| [Invite Candidates Via Email](actions/invite-candidates-via-email.md) | create | Invites candidates via email in TestDome. |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Test](actions/archive-test.md) | update | Archives a test in TestDome. |
| [Delete Test](actions/delete-test.md) | delete | Deletes an existing test from TestDome. |
| [Get Test](actions/get-test.md) | read | Retrieves a test from TestDome. |
| [Get Test Settings](actions/get-test-settings.md) | read | Retrieves test settings from TestDome. |
| [List Tests](actions/list-tests.md) | read | Retrieves tests from TestDome. |
| [Provide Test Proctoring Consent](actions/provide-test-proctoring-consent.md) | update | Provides proctoring consent for test candidates in TestDome. |
| [Unarchive Test](actions/unarchive-test.md) | update | Unarchives a test in TestDome. |
| [Update Test Cutoff Score](actions/update-test-cutoff-score.md) | update | Updates a test cutoff score in TestDome. |
| [Update Test Settings](actions/update-test-settings.md) | update | Updates test settings in TestDome. |
| [Update Test URL Settings](actions/update-test-url-settings.md) | update | Updates test URL settings in TestDome. |

### Test Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test URL](actions/create-test-url.md) | create | Creates a new test URL in TestDome. |
| [Update Test URL](actions/update-test-url.md) | update | Updates an existing test URL in TestDome. |

