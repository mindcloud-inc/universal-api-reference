# <img src="https://images.mindcloud.co/apps/icons/survalyzer_1775145589249.png" alt="Survalyzer logo" width="28" height="28"> Survalyzer: Universal API

Survalyzer provides survey, panel, interview, distribution, artifact, and webhook operations for the EU data center public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/survalyzer/latest
- **Actions:** 43
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://survalyzer.com
- **Vendor API docs:** https://developer.survalyzer.com/knowledge-base/public-api-eu/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (43)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create And Invite Members](actions/create-and-invite-members.md) | create |  |
| [Create Artifact](actions/create-artifact.md) | create |  |
| [Create Members](actions/create-members.md) | create |  |
| [Create Panel](actions/create-panel.md) | create |  |
| [Create Survey](actions/create-survey.md) | create |  |
| [Create WebHook](actions/create-web-hook.md) | create |  |
| [Delete Artifact](actions/delete-artifact.md) | delete |  |
| [Delete Distributor](actions/delete-distributor.md) | delete |  |
| [Delete Interview](actions/delete-interview.md) | delete |  |
| [Delete Members](actions/delete-members.md) | delete |  |
| [Delete Panel](actions/delete-panel.md) | delete |  |
| [Delete Sampling Project](actions/delete-sampling-project.md) | delete |  |
| [Delete Survey](actions/delete-survey.md) | delete |  |
| [Delete WebHook](actions/delete-web-hook.md) | delete |  |
| [Execute Workflow Transition](actions/execute-workflow-transition.md) | update |  |
| [Get Credit Balance](actions/get-credit-balance.md) | read |  |
| [Get Interview](actions/get-interview.md) | read |  |
| [Get Panel](actions/get-panel.md) | read |  |
| [Get Sampling Project](actions/get-sampling-project.md) | read |  |
| [Get Survey](actions/get-survey.md) | read |  |
| [Invite Members](actions/invite-members.md) | create |  |
| [List Artifacts](actions/list-artifacts.md) | read |  |
| [List Bounces](actions/list-bounces.md) | read |  |
| [List Distributors](actions/list-distributors.md) | read |  |
| [List Incentive Transactions](actions/list-incentive-transactions.md) | read |  |
| [List Incentives](actions/list-incentives.md) | read |  |
| [List Interviews](actions/list-interviews.md) | read |  |
| [List Interviews Compact](actions/list-interviews-compact.md) | read |  |
| [List Members](actions/list-members.md) | read |  |
| [List Message Templates](actions/list-message-templates.md) | read |  |
| [List Opt-Outs](actions/list-opt-outs.md) | read |  |
| [List Survey Links](actions/list-survey-links.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |
| [List WebHooks](actions/list-web-hooks.md) | read |  |
| [List Workflow Transitions](actions/list-workflow-transitions.md) | read |  |
| [Redeem Incentive Code](actions/redeem-incentive-code.md) | create |  |
| [Remind Members](actions/remind-members.md) | create |  |
| [Update Members](actions/update-members.md) | update |  |
| [Update Opt-Outs](actions/update-opt-outs.md) | update |  |
| [Update Panel](actions/update-panel.md) | update |  |
| [Update Survey](actions/update-survey.md) | update |  |
| [Update WebHook](actions/update-web-hook.md) | update |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read |  |

