# <img src="https://images.mindcloud.co/apps/icons/unleash-icon_1776801360560.png" alt="Unleash logo" width="28" height="28"> Unleash: Universal API

Unleash is a feature management platform for managing feature flags, projects, environments, strategies, segments, API tokens, users, and operational insights through the Unleash API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unleash/latest
- **Actions:** 376
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getunleash.io
- **Vendor API docs:** https://docs.getunleash.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get projects](actions/get-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unleash/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (376)

### [beta] Add Or Update Legal Value For The Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Add Or Update Legal Value For The Context Field](actions/updatecontextfieldlegalvalueforproject.md) | create | Adds or update legal value for the context field in Unleash. |

### [beta] Call A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Call A Signal Endpoint.](actions/callsignalendpoint.md) | create | Calls a signal endpoint in Unleash. |

### [beta] Change A Feature Environment Safeguard

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Change A Feature Environment Safeguard](actions/changefeatureenvsafeguard.md) | update | Changes a feature environment safeguard in Unleash. |

### [beta] Change A Release Plan Safeguard

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Change A Release Plan Safeguard](actions/changereleaseplansafeguard.md) | update | Changes a release plan safeguard in Unleash. |

### [beta] Configuration For The Actions Ui.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Configuration For The Actions Ui.](actions/getactionsconfig.md) | read | Retrieves the actions UI configuration from Unleash. |

### [beta] Connect To The Streaming Api.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Connect To The Streaming Api.](actions/connect.md) | read | Connects to the streaming API in Unleash. |

### [beta] Create A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create A Context Field](actions/createcontextfieldforproject.md) | create | Creates a context field in Unleash. |

### [beta] Create A Feature Link

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create A Feature Link](actions/createfeaturelink.md) | create | Creates a feature link in Unleash. |

### [beta] Create A Signal Endpoint Token For A Specific Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create A Signal Endpoint Token For A Specific Signal Endpoint.](actions/createsignalendpointtoken.md) | create | Creates a signal endpoint token for a specific signal endpoint in Unleash. |

### [beta] Create A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create A Signal Endpoint.](actions/createsignalendpoint.md) | create | Creates a signal endpoint in Unleash. |

### [beta] Create An Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create An Action Set.](actions/createactions.md) | create | Creates an action set in Unleash. |

### [beta] Create Or Update A Milestone Progression

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Create Or Update A Milestone Progression](actions/changemilestoneprogression.md) | update | Creates new or update a milestone progression in Unleash. |

### [beta] Delete A Feature Environment Safeguard

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Feature Environment Safeguard](actions/deletefeatureenvsafeguard.md) | delete | Deletes a feature environment safeguard from Unleash. |

### [beta] Delete A Feature Link

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Feature Link](actions/deletefeaturelink.md) | delete | Deletes a feature link from Unleash. |

### [beta] Delete A Milestone Progression

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Milestone Progression](actions/deletemilestoneprogression.md) | delete | Deletes a milestone progression from Unleash. |

### [beta] Delete A Release Plan Safeguard

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Release Plan Safeguard](actions/deletereleaseplansafeguard.md) | delete | Deletes a release plan safeguard from Unleash. |

### [beta] Delete A Signal Endpoint Token.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Signal Endpoint Token.](actions/deletesignalendpointtoken.md) | delete | Deletes a signal endpoint token from Unleash. |

### [beta] Delete A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete A Signal Endpoint.](actions/deletesignalendpoint.md) | delete | Deletes a signal endpoint from Unleash. |

### [beta] Delete An Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete An Action Set.](actions/deleteactions.md) | delete | Deletes an action set from Unleash. |

### [beta] Delete An Existing Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete An Existing Context Field](actions/deletecontextfieldforproject.md) | delete | Deletes an existing context field from Unleash. |

### [beta] Delete Flag Level Impact Metric Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete Flag Level Impact Metric Configuration](actions/deleteflagimpactmetricconfig.md) | delete | Deletes flag level impact metric configuration from Unleash. |

### [beta] Delete Instance Level Impact Metric Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete Instance Level Impact Metric Configuration](actions/deleteinstanceimpactmetricconfig.md) | delete | Deletes instance level impact metric configuration from Unleash. |

### [beta] Delete Legal Value For The Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Delete Legal Value For The Context Field](actions/deletecontextfieldlegalvalueforproject.md) | delete | Deletes legal value for the context field from Unleash. |

### [beta] Disables A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Disables A Signal Endpoint.](actions/disablesignalendpoint.md) | create | Disables a signal endpoint in Unleash. |

### [beta] Disables An Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Disables An Action Set.](actions/disableactions.md) | create | Disables an action set in Unleash. |

### [beta] Disconnect All Clients.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Disconnect All Clients.](actions/disconnectall.md) | create | Disconnects all clients in Unleash. |

### [beta] Enables A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Enables A Signal Endpoint.](actions/enablesignalendpoint.md) | create | Enables a signal endpoint in Unleash. |

### [beta] Enables An Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Enables An Action Set.](actions/enableactions.md) | create | Enables an action set in Unleash. |

### [beta] Get Action Events For A Specific Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Action Events For A Specific Action Set.](actions/getactionsevents.md) | read | Retrieves action events for a specific action set from Unleash. |

### [beta] Get Aggregated Metered Connections For A Given Time Period.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Aggregated Metered Connections For A Given Time Period.](actions/getconnectionsforperiod.md) | read | Retrieves aggregated metered connections for a given time period from Unleash. |

### [beta] Get Aggregated Metered Requests For A Given Time Period.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Aggregated Metered Requests For A Given Time Period.](actions/getrequestsforperiod.md) | read | Retrieves aggregated metered requests for a given time period from Unleash. |

### [beta] Get All Features Lifecycle Stage Count

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get All Features Lifecycle Stage Count](actions/getfeaturelifecyclestagecount.md) | read | Retrieves features lifecycle stage count from Unleash. |

### [beta] Get All Signal Endpoint Tokens For A Specific Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get All Signal Endpoint Tokens For A Specific Signal Endpoint.](actions/getsignalendpointtokens.md) | read | Retrieves signal endpoint tokens for a specific signal endpoint from Unleash. |

### [beta] Get All Signal Endpoints.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get All Signal Endpoints.](actions/getsignalendpoints.md) | read | Retrieves signal endpoints from Unleash. |

### [beta] Get All Signals That Match The Query Parameter Criteria.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get All Signals That Match The Query Parameter Criteria.](actions/getsignals.md) | read | Retrieves signals that match the query parameter criteria from Unleash. |

### [beta] Get Feature Lifecycle

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Feature Lifecycle](actions/getfeaturelifecycle.md) | read | Retrieves feature lifecycle from Unleash. |

### [beta] Get Impact Metrics Configuration For The Instance

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Impact Metrics Configuration For The Instance](actions/getinstanceimpactmetricsconfigs.md) | read | Retrieves impact metrics configuration for the instance from Unleash. |

### [beta] Get Impact Metrics Configurations For A Single Feature

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Impact Metrics Configurations For A Single Feature](actions/getflagimpactmetricsconfigsbyfeature.md) | read | Retrieves impact metrics configurations for a single feature from Unleash. |

### [beta] Get Partial Updates (sdk)

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Partial Updates (Sdk)](actions/get-api-client-delta.md) | read | Retrieves partial updates SDK from Unleash. |

### [beta] Get Personal Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Personal Dashboard](actions/getpersonaldashboard.md) | read | Retrieves personal dashboard from Unleash. |

### [beta] Get Personal Project Details

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Personal Project Details](actions/getpersonaldashboardprojectdetails.md) | read | Retrieves personal project details from Unleash. |

### [beta] Get Project Status

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Project Status](actions/getprojectstatus.md) | read | Retrieves project status from Unleash. |

### [beta] Get Signals Originated From A Specific Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Signals Originated From A Specific Signal Endpoint.](actions/getsignalendpointsignals.md) | read | Retrieves signals originated from a specific signal endpoint from Unleash. |

### [beta] Get Strategies That Use A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Get Strategies That Use A Context Field](actions/getstrategiesbycontextfieldforproject.md) | read | Retrieves strategies that use a context field from Unleash. |

### [beta] Gets Configured Context Fields

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Gets Configured Context Fields](actions/getcontextfieldsforproject.md) | read | Retrieves configured context fields from Unleash. |

### [beta] Gets Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Gets Context Field](actions/getcontextfieldforproject.md) | read | Retrieves context field from Unleash. |

### [beta] List Action Sets.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] List Action Sets.](actions/getactions.md) | read | Retrieves action sets from Unleash. |

### [beta] Resume Paused Milestone Progressions

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Resume Paused Milestone Progressions](actions/resumemilestoneprogressions.md) | create | Resumes paused milestone progressions in Unleash. |

### [beta] Save Flag Level Impact Metrics Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Save Flag Level Impact Metrics Configuration](actions/savefeatureimpactmetricsconfig.md) | create | Saves flag-level impact metrics configuration in Unleash. |

### [beta] Save Instance Level Impact Metrics Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Save Instance Level Impact Metrics Configuration](actions/saveinstanceimpactmetricsconfig.md) | create | Saves instance-level impact metrics configuration in Unleash. |

### [beta] Set Feature Completed

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Set Feature Completed](actions/complete.md) | create | Sets feature completed in Unleash. |

### [beta] Set Feature Uncompleted

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Set Feature Uncompleted](actions/uncomplete.md) | create | Sets feature uncompleted in Unleash. |

### [beta] Subscribe To Email Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Subscribe To Email Subscription](actions/subscribeemailsubscription.md) | update | Subscribes to an email subscription in Unleash. |

### [beta] Unsubscribe From Email Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Unsubscribe From Email Subscription](actions/unsubscribeemailsubscription.md) | delete | Unsubscribes from an email subscription in Unleash. |

### [beta] Update A Feature Link

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update A Feature Link](actions/updatefeaturelink.md) | update | Updates a feature link in Unleash. |

### [beta] Update A Milestone Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update A Milestone Strategy](actions/updateprojectmilestonestrategy.md) | update | Updates a milestone strategy in Unleash. |

### [beta] Update A Signal Endpoint Token.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update A Signal Endpoint Token.](actions/updatesignalendpointtoken.md) | update | Updates a signal endpoint token in Unleash. |

### [beta] Update A Signal Endpoint.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update A Signal Endpoint.](actions/updatesignalendpoint.md) | update | Updates a signal endpoint in Unleash. |

### [beta] Update An Action Set.

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update An Action Set.](actions/updateactions.md) | update | Updates an action set in Unleash. |

### [beta] Update An Existing Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Update An Existing Context Field](actions/updatecontextfieldforproject.md) | update | Updates an existing context field in Unleash. |

### [beta] Validate A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [[Beta] Validate A Context Field](actions/validatecontextfieldnameforproject.md) | create | Validates a context field in Unleash. |

### Accepts Errors From The Ui Client

| Action | Operation | Description |
| --- | --- | --- |
| [Accepts Errors From The Ui Client](actions/uiobservability.md) | create | Accepts errors from the UI client in Unleash. |

### Add A Feature Dependency.

| Action | Operation | Description |
| --- | --- | --- |
| [Add A Feature Dependency.](actions/addfeaturedependency.md) | create | Adds a feature dependency in Unleash. |

### Add A New Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Add A New Feature Flag](actions/createfeature.md) | create | Adds a new feature flag in Unleash. |

### Add A Release Plan.

| Action | Operation | Description |
| --- | --- | --- |
| [Add A Release Plan.](actions/addreleaseplan.md) | create | Adds a release plan in Unleash. |
| [Add A Release Plan.](actions/oldaddreleaseplan.md) | create |  |

### Add A Strategy To A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Add A Strategy To A Feature Flag](actions/addfeaturestrategy.md) | create | Adds a strategy to a feature flag in Unleash. |

### Add A User Via A Signup Token

| Action | Operation | Description |
| --- | --- | --- |
| [Add A User Via A Signup Token](actions/addpublicsignuptokenuser.md) | create | Adds a user via a signup token in Unleash. |

### Add An Environment To A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Add An Environment To A Project.](actions/addenvironmenttoproject.md) | create | Adds an environment to a project in Unleash. |

### Add Feature To Favorites

| Action | Operation | Description |
| --- | --- | --- |
| [Add Feature To Favorites](actions/addfavoritefeature.md) | create | Adds a feature to favorites in Unleash. |

### Add Or Update Legal Value For The Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Or Update Legal Value For The Context Field](actions/updatecontextfieldlegalvalue.md) | create | Adds or update legal value for the context field in Unleash. |

### Add Project To Favorites

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project To Favorites](actions/addfavoriteproject.md) | create | Adds a project to favorites in Unleash. |

### Adds A Milestone To A Release Template.

| Action | Operation | Description |
| --- | --- | --- |
| [Adds A Milestone To A Release Template.](actions/addmilestonetoreleasetemplate.md) | create | Adds a milestone to a release template in Unleash. |

### Adds A Strategy To A Milestone.

| Action | Operation | Description |
| --- | --- | --- |
| [Adds A Strategy To A Milestone.](actions/post-api-admin-release-plan-templates-templateid-milestones-milestoneid-strategies.md) | create | Adds a strategy to a milestone in Unleash. |

### Adds A Tag To A Feature.

| Action | Operation | Description |
| --- | --- | --- |
| [Adds A Tag To A Feature.](actions/post-api-admin-features-featurename-tags.md) | create | Adds a tag to a feature in Unleash. |

### Adds A Tag To The Specified Features

| Action | Operation | Description |
| --- | --- | --- |
| [Adds A Tag To The Specified Features](actions/addtagtofeatures.md) | update | Adds a tag to the specified features in Unleash. |

### Approve A User Access Request.

| Action | Operation | Description |
| --- | --- | --- |
| [Approve A User Access Request.](actions/approveuseraccessrequest.md) | create | Approves a user access request in Unleash. |

### Archive A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Archive A Feature Flag](actions/archivefeature.md) | delete | Archives a feature flag in Unleash. |

### Archive Project

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Project](actions/archiveproject.md) | create | Archives a project in Unleash. |

### Archives A Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Archives A Feature](actions/deletefeature.md) | delete | Archives a feature in Unleash. |

### Archives A List Of Features

| Action | Operation | Description |
| --- | --- | --- |
| [Archives A List Of Features](actions/archivefeatures.md) | create | Archives a list of features in Unleash. |

### Archives A Release Template By Its Id.

| Action | Operation | Description |
| --- | --- | --- |
| [Archives A Release Template By Its Id.](actions/archivereleasetemplate.md) | create | Archives a release template by its id in Unleash. |

### Batch Evaluate An Unleash Context Against A Set Of Environments And Projects.

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Evaluate An Unleash Context Against A Set Of Environments And Projects.](actions/getadvancedplayground.md) | create | Evaluates an Unleash context across environments and projects. |

### Bulk Disable A List Of Features

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Disable A List Of Features](actions/bulktogglefeaturesenvironmentoff.md) | create | Disables a list of features in Unleash. |

### Bulk Enable A List Of Features

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enable A List Of Features](actions/bulktogglefeaturesenvironmenton.md) | create | Enables a list of features in Unleash. |

### Change Password For A User

| Action | Operation | Description |
| --- | --- | --- |
| [Change Password For A User](actions/changeuserpassword.md) | create | Changes a user's password in Unleash. |

### Change Request Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search change requests](actions/search-change-requests.md) | read | Searches change requests in Unleash. |

### Change Specific Properties Of A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Change Specific Properties Of A Strategy](actions/patchfeaturestrategy.md) | update | Changes specific strategy properties in Unleash. |

### Change Your Own Password

| Action | Operation | Description |
| --- | --- | --- |
| [Change Your Own Password](actions/changemypassword.md) | create | Changes your password in Unleash. |

### Changes A User Password

| Action | Operation | Description |
| --- | --- | --- |
| [Changes A User Password](actions/changepassword.md) | create | Changes a user password in Unleash. |

### Check Dependencies Exist.

| Action | Operation | Description |
| --- | --- | --- |
| [Check Dependencies Exist.](actions/checkdependenciesexist.md) | read | Checks dependencies exist in Unleash. |

### Check Which Tokens Are Valid

| Action | Operation | Description |
| --- | --- | --- |
| [Check Which Tokens Are Valid](actions/getvalidtokens.md) | create | Checks which tokens are valid in Unleash. |

### Clone A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Clone A Feature Flag](actions/clonefeature.md) | create | Clones a feature flag in Unleash. |

### Clones An Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Clones An Environment](actions/cloneenvironment.md) | create | Clones an environment in Unleash. |

### Configure Project Access

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Project Access](actions/addaccesstoproject.md) | create | Configures project access in Unleash. |

### Create (overwrite) Variants For A Feature Flag In Multiple Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Create (Overwrite) Variants For A Feature Flag In Multiple Environments](actions/overwritefeaturevariantsonenvironments.md) | update | Creates or overwrites feature variants across environments in Unleash. |

### Create (overwrite) Variants For A Feature In An Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Create (Overwrite) Variants For A Feature In An Environment](actions/overwriteenvironmentfeaturevariants.md) | update | Creates or overwrites feature variants in an environment in Unleash. |

### Create A Banner.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Banner.](actions/createbanner.md) | create | Creates a banner in Unleash. |

### Create A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Context Field](actions/createcontextfield.md) | create | Creates a context field in Unleash. |

### Create A New Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Addon](actions/createaddon.md) | create | Creates a new addon in Unleash. |

### Create A New Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Group](actions/creategroup.md) | create | Creates a new group in Unleash. |

### Create A New Personal Access Token (pat) For The Current User.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Personal Access Token (Pat) For The Current User.](actions/createpat.md) | create | Creates a new personal access token (PAT) for the current user in Unleash. |

### Create A New Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Role](actions/createrole.md) | create | Creates a new role in Unleash. |

### Create A New Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Segment](actions/createsegment.md) | create | Creates a new segment in Unleash. |

### Create A New Tag.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Tag.](actions/createtag.md) | create | Creates a new tag in Unleash. |

### Create A New User

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New User](actions/createuser.md) | create | Creates a new user in Unleash. |

### Create A Project Api Token.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Project Api Token.](actions/createprojectapitoken.md) | create | Creates a project API token in Unleash. |

### Create A Public Signup Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Public Signup Token](actions/createpublicsignuptoken.md) | create | Creates a public signup token in Unleash. |

### Create A Release Template.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Release Template.](actions/createreleasetemplate.md) | create | Creates a release template in Unleash. |

### Create A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Service Account.](actions/createserviceaccount.md) | create | Creates a service account in Unleash. |

### Create A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Strategy](actions/post-api-admin-strategies.md) | create | Creates a strategy in Unleash. |

### Create A Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Tag Type](actions/createtagtype.md) | create | Creates a tag type in Unleash. |

### Create A Token For A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Create A Token For A Service Account.](actions/createserviceaccounttoken.md) | create | Creates a token for a service account in Unleash. |

### Create An Application To Connect Reported Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Create An Application To Connect Reported Metrics](actions/createapplication.md) | create | Creates an application to connect reported metrics in Unleash. |

### Create Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Api Token](actions/createapitoken.md) | create | Creates a new API token in Unleash. |

### Create Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/createproject.md) | create | Creates a new project in Unleash. |

### Create/add Change To A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create/Add Change To A Change Request](actions/changerequest.md) | create | Creates or adds a change to a request in Unleash. |

### Creates A New Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Creates A New Environment](actions/createenvironment.md) | create | Creates a new environment in Unleash. |

### Delete A Banner.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Banner.](actions/deletebanner.md) | delete | Deletes a banner from Unleash. |

### Delete A Custom Role

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Custom Role](actions/deleterole.md) | delete | Deletes a custom role from Unleash. |

### Delete A Personal Access Token (pat) For The Current User.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Personal Access Token (Pat) For The Current User.](actions/deletepat.md) | delete | Deletes a personal access token (PAT) for the current user from Unleash. |

### Delete A Project Api Token.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Project Api Token.](actions/deleteprojectapitoken.md) | delete | Deletes a project API token from Unleash. |

### Delete A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Service Account.](actions/deleteserviceaccount.md) | delete | Deletes a service account from Unleash. |

### Delete A Single Group

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Single Group](actions/deletegroup.md) | delete | Deletes a single group from Unleash. |

### Delete A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Strategy](actions/delete-api-admin-strategies-name.md) | delete | Deletes a strategy from Unleash. |

### Delete A Strategy From A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Strategy From A Feature Flag](actions/deletefeaturestrategy.md) | delete | Deletes a strategy from a feature flag from Unleash. |

### Delete A Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Tag Type](actions/deletetagtype.md) | delete | Deletes a tag type from Unleash. |

### Delete A Tag.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Tag.](actions/deletetag.md) | delete | Deletes a tag from Unleash. |

### Delete A Token For A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A Token For A Service Account.](actions/deleteserviceaccounttoken.md) | delete | Deletes a token for a service account from Unleash. |

### Delete A User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete A User](actions/deleteuser.md) | delete | Deletes a user from Unleash. |

### Delete All Scim Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Delete All Scim Groups](actions/deletescimgroups.md) | delete | Deletes all SCIM groups from Unleash. |

### Delete All Scim Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete All Scim Users](actions/deletescimusers.md) | delete | Deletes all SCIM users from Unleash. |

### Delete An Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Delete An Addon](actions/deleteaddon.md) | delete | Deletes an addon from Unleash. |

### Delete An Application

| Action | Operation | Description |
| --- | --- | --- |
| [Delete An Application](actions/deleteapplication.md) | delete | Deletes an application from Unleash. |

### Delete An Existing Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Delete An Existing Context Field](actions/deletecontextfield.md) | delete | Deletes an existing context field from Unleash. |

### Delete Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Api Token](actions/deleteapitoken.md) | delete | Deletes an API token from Unleash. |

### Delete Legal Value For The Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Legal Value For The Context Field](actions/deletecontextfieldlegalvalue.md) | delete | Deletes legal value for the context field from Unleash. |

### Delete Project

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/deleteproject.md) | delete | Deletes a project from Unleash. |

### Deletes A Change Request By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes A Change Request By Id](actions/deletechangerequest.md) | delete | Deletes a change request by id from Unleash. |

### Deletes A Feature Dependency.

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes A Feature Dependency.](actions/deletefeaturedependency.md) | delete | Deletes a feature dependency from Unleash. |

### Deletes A List Of Features

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes A List Of Features](actions/deletefeatures.md) | create | Deletes a list of features from Unleash. |

### Deletes A Release Template By Its Id.

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes A Release Template By Its Id.](actions/deletereleasetemplate.md) | delete | Deletes a release template by its id from Unleash. |

### Deletes A Segment By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes A Segment By Id](actions/removesegment.md) | delete | Deletes a segment by id from Unleash. |

### Deletes An Environment By Name

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes An Environment By Name](actions/removeenvironment.md) | delete | Deletes an environment by name from Unleash. |

### Deletes Feature Dependencies.

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes Feature Dependencies.](actions/deletefeaturedependencies.md) | delete | Deletes a feature dependencies from Unleash. |

### Deletes Inactive Users

| Action | Operation | Description |
| --- | --- | --- |
| [Deletes Inactive Users](actions/deleteinactiveusers.md) | create | Deletes an inactive users from Unleash. |

### Deprecate A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Deprecate A Strategy](actions/post-api-admin-strategies-strategyname-deprecate.md) | create | Deprecates a strategy in Unleash. |

### Disable A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Disable A Feature Flag](actions/togglefeatureenvironmentoff.md) | create | Disables a feature flag in Unleash. |

### Disables A Banner.

| Action | Operation | Description |
| --- | --- | --- |
| [Disables A Banner.](actions/disablebanner.md) | create | Disables a banner in Unleash. |

### Discards A Change From A Change Request By Change Id

| Action | Operation | Description |
| --- | --- | --- |
| [Discards A Change From A Change Request By Change Id](actions/deletechange.md) | delete | Discards a change from a change request by change id in Unleash. |

### Edits A Single Change In A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [Edits A Single Change In A Change Request](actions/editchange.md) | update | Edits a single change in a change request in Unleash. |

### Enable A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Enable A Feature Flag](actions/togglefeatureenvironmenton.md) | create | Enables a feature flag in Unleash. |

### Enabled/disabled Maintenance Mode

| Action | Operation | Description |
| --- | --- | --- |
| [Enabled/Disabled Maintenance Mode](actions/togglemaintenance.md) | create | Toggles maintenance mode in Unleash. |

### Enables A Banner.

| Action | Operation | Description |
| --- | --- | --- |
| [Enables A Banner.](actions/enablebanner.md) | create | Enables a banner in Unleash. |

### Evaluate An Unleash Context Against A Change Request Preview.

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate An Unleash Context Against A Change Request Preview.](actions/getchangerequestplayground.md) | create | Evaluates a change request preview against an Unleash context. |

### Evaluate An Unleash Context Against A Set Of Environments And Projects.

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate An Unleash Context Against A Set Of Environments And Projects.](actions/getplayground.md) | create | Evaluates an Unleash context across environments and projects. |

### Export Feature Flags From An Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Export Feature Flags From An Environment](actions/post-api-admin-features-batch-export.md) | create | Exports feature flags from an environment in Unleash. |

### Generates A New Scim Api Token.

| Action | Operation | Description |
| --- | --- | --- |
| [Generates A New Scim Api Token.](actions/generatenewtoken.md) | create | Generates a new SCIM API token in Unleash. |

### Get A Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Feature](actions/getfeature.md) | read | Retrieves a feature from Unleash. |

### Get A Feature Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Feature Environment](actions/getfeatureenvironment.md) | read | Retrieves a feature environment from Unleash. |

### Get A Health Report For A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Health Report For A Project.](actions/getprojecthealthreport.md) | read | Retrieves a health report for a project from Unleash. |

### Get A List Of All Applications For A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Get A List Of All Applications For A Project.](actions/getprojectapplications.md) | read | Retrieves applications for a project from Unleash. |

### Get A List Of All Flag Creators For A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Get A List Of All Flag Creators For A Project.](actions/getprojectflagcreators.md) | read | Retrieves flag creators for a project from Unleash. |

### Get A List Of All Users That Have Created Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get A List Of All Users That Have Created Events](actions/geteventcreators.md) | read | Retrieves users that have created events from Unleash. |

### Get A List Of Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get A List Of Groups](actions/getgroups.md) | read | Retrieves groups from Unleash. |

### Get A List Of Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get A List Of Roles](actions/getroles.md) | read | Retrieves roles from Unleash. |

### Get A Release Template By Its Id.

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Release Template By Its Id.](actions/getreleasetemplate.md) | read | Retrieves a release template by its id from Unleash. |

### Get A Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Segment](actions/getsegment.md) | read | Retrieves a segment from Unleash. |

### Get A Single Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Single Feature Flag](actions/get-api-client-features-featurename.md) | read | Retrieves a feature flag from Unleash. |

### Get A Single Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Single Group](actions/getgroup.md) | read | Retrieves a group from Unleash. |

### Get A Single Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Single Role](actions/getrolebyid.md) | read | Retrieves a role from Unleash. |

### Get A Specific Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Specific Addon](actions/getaddon.md) | read | Retrieves a specific addon from Unleash. |

### Get A Strategy Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Strategy Configuration](actions/getfeaturestrategy.md) | read | Retrieves a strategy configuration from Unleash. |

### Get A Strategy Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Strategy Definition](actions/get-api-admin-strategies-name.md) | read | Retrieves a strategy definition from Unleash. |

### Get A Tag By Type And Value.

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Tag By Type And Value.](actions/gettag.md) | read | Retrieves a tag by type and value from Unleash. |

### Get A Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Tag Type](actions/gettagtype.md) | read | Retrieves a tag type from Unleash. |

### Get Aggregated Traffic Data For A Given Time Period.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregated Traffic Data For A Given Time Period.](actions/gettrafficdatausageforperiod.md) | read | Retrieves aggregated traffic data for a given time period from Unleash. |

### Get All Addons And Providers

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Addons And Providers](actions/getaddons.md) | read | Retrieves addons and providers from Unleash. |

### Get All Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Applications](actions/getapplications.md) | read | Retrieves applications from Unleash. |

### Get All Banners.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Banners.](actions/getbanners.md) | read | Retrieves banners from Unleash. |

### Get All Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Environments](actions/getallenvironments.md) | read | Retrieves environments from Unleash. |

### Get All Events Related To A Specific Feature Flag.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Events Related To A Specific Feature Flag.](actions/geteventsfortoggle.md) | read | Retrieves events related to a specific feature flag from Unleash. |

### Get All Feature Types

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Feature Types](actions/get-api-admin-feature-types.md) | read | Retrieves feature types from Unleash. |

### Get All Features In A Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Features In A Project](actions/getfeatures.md) | read | Retrieves features in a project from Unleash. |

### Get All Flags (sdk)

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Flags (Sdk)](actions/get-api-client-features.md) | read | Retrieves all feature flags for SDKs from Unleash. |

### Get All Login Events.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Login Events.](actions/getloginhistory.md) | read | Retrieves login events from Unleash. |

### Get All Pending User Access Requests.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Pending User Access Requests.](actions/getuseraccessrequests.md) | read | Retrieves pending user access requests from Unleash. |

### Get All Personal Access Tokens (pats) For The Current User.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Personal Access Tokens (Pats) For The Current User.](actions/getpats.md) | read | Retrieves personal access tokens (PATs) for the current user from Unleash. |

### Get All Release Templates.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Release Templates.](actions/getreleasetemplates.md) | read | Retrieves release templates from Unleash. |

### Get All Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Segments](actions/getsegments.md) | read | Retrieves segments from Unleash. |

### Get All Strategies

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Strategies](actions/get-api-admin-strategies.md) | read | Retrieves strategies from Unleash. |

### Get All Tag Types

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Tag Types](actions/gettagtypes.md) | read | Retrieves tag types from Unleash. |

### Get All Tags For A Feature.

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Tags For A Feature.](actions/get-api-admin-features-featurename-tags.md) | read | Retrieves tags for a feature from Unleash. |

### Get All Users And [root Roles](https://docs.getunleash.io/concepts/rbac#predefin

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Users And [Root Roles](Https://Docs.Getunleash.Io/Concepts/Rbac#Predefin](actions/getusers.md) | read | Retrieves users and [root roles](https://docs.getunleash.io/concepts/rbac#predefined-roles) from Unleash. |

### Get An Overview Of A Project Insights.

| Action | Operation | Description |
| --- | --- | --- |
| [Get An Overview Of A Project Insights.](actions/getprojectinsights.md) | read | Retrieves an overview of a project insights from Unleash. |

### Get An Overview Of A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Get An Overview Of A Project.](actions/getprojectoverview.md) | read | Retrieves an overview of a project from Unleash. |

### Get An Overview Project Dora Metrics.

| Action | Operation | Description |
| --- | --- | --- |
| [Get An Overview Project Dora Metrics.](actions/getprojectdora.md) | read | Retrieves an overview project dora metrics from Unleash. |

### Get Api Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Api Tokens](actions/getallapitokens.md) | read | Retrieves API tokens from Unleash. |

### Get Api Tokens By Name

| Action | Operation | Description |
| --- | --- | --- |
| [Get Api Tokens By Name](actions/getapitokensbyname.md) | read | Retrieves API tokens by name from Unleash. |

### Get Api Tokens For Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Api Tokens For Project.](actions/getprojectapitokens.md) | read | Retrieves api tokens for project from Unleash. |

### Get Application Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Data](actions/getapplication.md) | read | Retrieves application data from Unleash. |

### Get Application Environment Instances (last 24h)

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Environment Instances (Last 24H)](actions/getapplicationenvironmentinstances.md) | read | Retrieves application environment instances (Last 24h) from Unleash. |

### Get Application Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Overview](actions/getapplicationoverview.md) | read | Retrieves application overview from Unleash. |

### Get Basic User And Group Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Basic User And Group Information](actions/getbaseusersandgroups.md) | read | Retrieves basic user and group information from Unleash. |

### Get Detailed Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Detailed Invoices](actions/getdetailedinvoices.md) | read | Retrieves Detailed Invoices from Unleash. |

### Get Feature Flag Strategies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature Flag Strategies](actions/getfeaturestrategies.md) | read | Retrieves feature flag strategies from Unleash. |

### Get Feature Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature Metrics](actions/getrawfeaturemetrics.md) | read | Retrieves feature metrics from Unleash. |

### Get Instance Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instance Information](actions/getinstanceinsights.md) | read | Retrieves instance information from Unleash. |

### Get Instance Operational Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instance Operational Status](actions/gethealth.md) | read | Retrieves instance operational status from Unleash. |

### Get Instance Readiness Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instance Readiness Status](actions/getready.md) | read | Retrieves instance readiness status from Unleash. |

### Get Integration Events For A Specific Integration Configuration.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Events For A Specific Integration Configuration.](actions/getintegrationevents.md) | read | Retrieves integration events for a specific integration configuration from Unleash. |

### Get Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoices](actions/getinvoices.md) | read | Retrieves Invoices from Unleash. |

### Get Lifecycle Trends

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lifecycle Trends](actions/getlifecycletrends.md) | read | Retrieves lifecycle trends from Unleash. |

### Get Maintenance Mode Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Maintenance Mode Status](actions/getmaintenance.md) | read | Retrieves maintenance mode status from Unleash. |

### Get Metrics In Prometheus Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metrics In Prometheus Format](actions/getprometheusmetrics.md) | read | Retrieves metrics in Prometheus format from Unleash. |

### Get Oidc Auth Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Oidc Auth Settings](actions/getoidcsettings.md) | read | Retrieves OIDC auth settings from Unleash. |

### Get Or Create Valid Tokens For The Requested Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Or Create Valid Tokens For The Requested Environment](actions/edgecreateorreturntokens.md) | create | Retrieves or creates valid tokens for an environment in Unleash. |

### Get Outdated Project Sdks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outdated Project Sdks](actions/getoutdatedprojectsdks.md) | read | Retrieves outdated project SDKs from Unleash. |

### Get Outdated Sdks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outdated Sdks](actions/getoutdatedsdks.md) | read | Retrieves outdated SDKs from Unleash. |

### Get Project Role Mappings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Role Mappings](actions/getroleprojectaccess.md) | read | Retrieves project-role mappings from Unleash. |

### Get Public Signup Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public Signup Tokens](actions/getallpublicsignuptokens.md) | read | Retrieves public signup tokens from Unleash. |

### Get Release Plans.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Release Plans.](actions/getreleaseplans.md) | read | Retrieves release plans from Unleash. |
| [Get Release Plans.](actions/oldgetreleaseplans.md) | read |  |

### Get Roles For Currently Logged In User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roles For Currently Logged In User](actions/getuserroles.md) | read | Retrieves roles for currently logged in user from Unleash. |

### Get Saml Auth Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Saml Auth Settings](actions/getsamlsettings.md) | read | Retrieves SAML auth settings from Unleash. |

### Get Scheduled Change Requests Matching A Query.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduled Change Requests Matching A Query.](actions/getscheduledchangerequests.md) | read | Retrieves scheduled change requests matching a query from Unleash. |

### Get Scim Settings.

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scim Settings.](actions/getscimsettings.md) | read | Retrieves SCIM settings from Unleash. |

### Get Signup Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signup Data](actions/getsignupdata.md) | read | Retrieves signup data from Unleash. |

### Get Simple Auth Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Simple Auth Settings](actions/getsimplesettings.md) | read | Retrieves Simple auth settings from Unleash. |

### Get Stored Custom Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stored Custom Metrics](actions/getcustommetrics.md) | read | Retrieves stored custom metrics from Unleash. |

### Get Strategies That Reference Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Strategies That Reference Segment](actions/get-api-admin-segments-id-strategies.md) | read | Retrieves strategies that reference segment from Unleash. |

### Get Strategies That Use A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Strategies That Use A Context Field](actions/get-api-admin-context-contextfield-strategies.md) | read | Retrieves strategies that use a context field from Unleash. |

### Get Strategy Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Strategy Segments](actions/get-api-admin-segments-strategies-strategyid.md) | read | Retrieves strategy segments from Unleash. |

### Get Telemetry Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Telemetry Settings](actions/gettelemetrysettings.md) | read | Retrieves telemetry settings from Unleash. |

### Get The Environment With `name`

| Action | Operation | Description |
| --- | --- | --- |
| [Get The Environment With `Name`](actions/getenvironment.md) | read | Retrieves the named environment from Unleash. |

### Get The Environments Available To A Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get The Environments Available To A Project](actions/getprojectenvironments.md) | read | Retrieves the environments available to a project from Unleash. |

### Get The Most Recent Events From The Unleash Instance Or All Events Related To A

| Action | Operation | Description |
| --- | --- | --- |
| [Get The Most Recent Events From The Unleash Instance Or All Events Related To A](actions/getevents.md) | read | Retrieves recent instance or project events from Unleash. |

### Get The Number Of Change Requests You Can Do Something With

| Action | Operation | Description |
| --- | --- | --- |
| [Get The Number Of Change Requests You Can Do Something With](actions/getactionablechangerequests.md) | read | Retrieves the number of change requests you can do something with from Unleash. |

### Get Total Count Of Admin Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Count Of Admin Accounts](actions/getadmincount.md) | read | Retrieves total count of admin accounts from Unleash. |

### Get Ui Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ui Configuration](actions/getuiconfig.md) | read | Retrieves UI configuration from Unleash. |

### Get Unknown Flags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unknown Flags](actions/getunknownflags.md) | read | Retrieves unknown flags from Unleash. |

### Get User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/getuser.md) | read | Retrieves user from Unleash. |

### Get Users And Groups In Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users And Groups In Project](actions/getprojectaccess.md) | read | Retrieves users and groups in project from Unleash. |

### Get Variants For A Feature In An Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variants For A Feature In An Environment](actions/getenvironmentfeaturevariants.md) | read | Retrieves variants for a feature in an environment from Unleash. |

### Get Your Own User Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Your Own User Details](actions/getme.md) | read | Retrieves your own user details from Unleash. |

### Get Your Own User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Your Own User Profile](actions/getprofile.md) | read | Retrieves your own user profile from Unleash. |

### Gets Access Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Access Overview](actions/getaccessoverview.md) | read | Retrieves access overview from Unleash. |

### Gets Available Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Available Permissions](actions/getpermissions.md) | read | Retrieves available permissions from Unleash. |

### Gets Configured Context Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Configured Context Fields](actions/getcontextfields.md) | read | Retrieves configured context fields from Unleash. |

### Gets Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Context Field](actions/getcontextfield.md) | read | Retrieves context field from Unleash. |

### Gets Inactive Users

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Inactive Users](actions/getinactiveusers.md) | read | Retrieves inactive users from Unleash. |

### Gets Usage Data

| Action | Operation | Description |
| --- | --- | --- |
| [Gets Usage Data](actions/getrequestspersecond.md) | read | Retrieves usage data from Unleash. |

### Heartbeat For Enterprise Edge Instances.

| Action | Operation | Description |
| --- | --- | --- |
| [Heartbeat For Enterprise Edge Instances.](actions/edgeinstanceheartbeat.md) | create | Sends a heartbeat for Enterprise Edge instances in Unleash. |

### Import Feature Flags

| Action | Operation | Description |
| --- | --- | --- |
| [Import Feature Flags](actions/post-api-admin-features-batch-import.md) | create | Imports feature flags into Unleash. |

### Instance Usage Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Instance Usage Statistics](actions/getinstanceadminstats.md) | read | Retrieves instance usage statistics from Unleash. |
| [Instance Usage Statistics](actions/getinstanceadminstatscsv.md) | read | Retrieves instance usage statistics from Unleash. |

### Last Hour Of Usage And A List Of Applications That Have Reported Seeing This Fea

| Action | Operation | Description |
| --- | --- | --- |
| [Last Hour Of Usage And A List Of Applications That Have Reported Seeing This Fea](actions/getfeatureusagesummary.md) | read | Retrieves recent feature usage and reporting applications from Unleash. |

### List All Tags Of A Given Type.

| Action | Operation | Description |
| --- | --- | --- |
| [List All Tags Of A Given Type.](actions/gettagsbytype.md) | read | Retrieves all tags of a given type from Unleash. |

### List All Tags.

| Action | Operation | Description |
| --- | --- | --- |
| [List All Tags.](actions/gettags.md) | read | Retrieves all tags from Unleash. |

### List All Tokens For A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [List All Tokens For A Service Account.](actions/getserviceaccounttokens.md) | read | Retrieves all tokens for a service account from Unleash. |

### List Parent Feature Variants.

| Action | Operation | Description |
| --- | --- | --- |
| [List Parent Feature Variants.](actions/listparentvariantoptions.md) | read | Retrieves parent feature variants from Unleash. |

### List Parent Options.

| Action | Operation | Description |
| --- | --- | --- |
| [List Parent Options.](actions/listparentoptions.md) | read | Retrieves parent options from Unleash. |

### List Service Accounts.

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Accounts.](actions/getserviceaccounts.md) | read | Retrieves service accounts from Unleash. |

### Log In

| Action | Operation | Description |
| --- | --- | --- |
| [Log In](actions/login.md) | create | Logs in to Unleash. |

### Mark Features As Stale / Not Stale

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Features As Stale / Not Stale](actions/stalefeatures.md) | create | Marks features as stale / not stale in Unleash. |

### Mark Notifications As Read

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Notifications As Read](actions/marknotificationsasread.md) | create | Marks notifications as read in Unleash. |

### Modify A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Modify A Feature Flag](actions/patchfeature.md) | update | Updates a feature flag in Unleash. |

### Move Feature To Project

| Action | Operation | Description |
| --- | --- | --- |
| [Move Feature To Project](actions/changeproject.md) | create | Moves a feature to a project in Unleash. |

### Patch A Feature's Variants In An Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Patch A Feature's Variants In An Environment](actions/patchenvironmentsfeaturevariants.md) | update | Patches feature variants in an environment in Unleash. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get projects](actions/get-projects.md) | read | Retrieves projects from Unleash. |

### Reactivate A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Reactivate A Strategy](actions/post-api-admin-strategies-strategyname-reactivate.md) | create | Reactivates a strategy in Unleash. |

### Reads The Unleash License.

| Action | Operation | Description |
| --- | --- | --- |
| [Reads The Unleash License.](actions/readlicense.md) | read | Retrieves the license from Unleash. |

### Register A Client Sdk

| Action | Operation | Description |
| --- | --- | --- |
| [Register A Client Sdk](actions/registerclientapplication.md) | create | Registers a client SDK in Unleash. |
| [Register A Client Sdk](actions/registerfrontendclient.md) | create | Registers a client SDK in Unleash. |

### Register Client Usage Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Register Client Usage Metrics](actions/registerclientmetrics.md) | create | Registers a client usage metrics in Unleash. |
| [Register Client Usage Metrics](actions/registerfrontendmetrics.md) | create | Registers a client usage metrics in Unleash. |

### Register Edge Observability Metrics.

| Action | Operation | Description |
| --- | --- | --- |
| [Register Edge Observability Metrics.](actions/registeredgeobservabilitymetrics.md) | create | Registers an Edge observability metrics in Unleash. |

### Reject A User Access Request.

| Action | Operation | Description |
| --- | --- | --- |
| [Reject A User Access Request.](actions/rejectuseraccessrequest.md) | delete | Rejects a user access request in Unleash. |

### Remove A Release Plan.

| Action | Operation | Description |
| --- | --- | --- |
| [Remove A Release Plan.](actions/oldremovereleaseplan.md) | delete |  |
| [Remove A Release Plan.](actions/removereleaseplan.md) | delete | Removes a release plan from Unleash. |

### Remove An Environment From A Project.

| Action | Operation | Description |
| --- | --- | --- |
| [Remove An Environment From A Project.](actions/removeenvironmentfromproject.md) | delete | Removes an environment from a project from Unleash. |

### Remove Feature From Favorites

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Feature From Favorites](actions/removefavoritefeature.md) | delete | Removes a feature from favorites from Unleash. |

### Remove Project Access For A Group

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Project Access For A Group](actions/removegroupaccess.md) | delete | Removes project access for a group from Unleash. |

### Remove Project Access For A User

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Project Access For A User](actions/removeuseraccess.md) | delete | Removes project access for a user from Unleash. |

### Remove Project From Favorites

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Project From Favorites](actions/removefavoriteproject.md) | delete | Removes a project from favorites from Unleash. |

### Removes A Strategy Attached To A Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Removes A Strategy Attached To A Milestone](actions/delete-api-admin-release-plan-templates-templateid-milestones-milestoneid-strategies-strat.md) | delete | Removes a strategy attached to a milestone from Unleash. |

### Removes A Tag From A Feature.

| Action | Operation | Description |
| --- | --- | --- |
| [Removes A Tag From A Feature.](actions/delete-api-admin-features-featurename-tags-type-value.md) | delete | Removes a tag from a feature from Unleash. |

### Removes An Existing Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Removes An Existing Milestone](actions/removereleasetemplatemilestone.md) | delete | Removes an existing milestone from Unleash. |

### Reset Password

| Action | Operation | Description |
| --- | --- | --- |
| [Reset Password](actions/sendresetpasswordemail.md) | create | Sends a password reset email from Unleash. |

### Reset User Password

| Action | Operation | Description |
| --- | --- | --- |
| [Reset User Password](actions/resetuserpassword.md) | create | Resets a user's password in Unleash. |

### Retrieve A Token

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve A Token](actions/getpublicsignuptoken.md) | read | Retrieves a token from Unleash. |

### Retrieve Enabled Feature Flags For The Provided Context, Using Post.

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Enabled Feature Flags For The Provided Context, Using Post.](actions/getfrontendapifeatureswithpost.md) | create | Retrieves enabled feature flags for the provided context from Unleash using POST. |

### Retrieve Enabled Feature Flags For The Provided Context.

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Enabled Feature Flags For The Provided Context.](actions/getfrontendfeatures.md) | read | Retrieves enabled feature flags for the provided context from Unleash. |

### Retrieves A List Of Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves A List Of Notifications](actions/getnotifications.md) | read | Retrieves a list of notifications from Unleash. |

### Retrieves All Change Requests For A Project

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves All Change Requests For A Project](actions/getchangerequestsforproject.md) | read | Retrieves all change requests for a project from Unleash. |

### Retrieves All Licensed Users Data.

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves All Licensed Users Data.](actions/getalllicensedusers.md) | read | Retrieves all licensed users data from Unleash. |

### Retrieves All Pending Change Requests Referencing A Feature In The Project

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves All Pending Change Requests Referencing A Feature In The Project](actions/getpendingchangerequestsforfeature.md) | read | Retrieves all pending change requests referencing a feature in the project from Unleash. |

### Retrieves Change Request Configuration For A Project

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves Change Request Configuration For A Project](actions/getprojectchangerequestconfig.md) | read | Retrieves change request configuration for a project from Unleash. |

### Retrieves Number Of Project Change Requests In Each State

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves Number Of Project Change Requests In Each State](actions/getchangerequestscount.md) | read | Retrieves number of project change requests in each state from Unleash. |

### Retrieves One Change Request By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves One Change Request By Id](actions/getchangerequest.md) | read | Retrieves one change request by id from Unleash. |

### Retrieves Pending Change Requests In Configured Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieves Pending Change Requests In Configured Environments](actions/getopenchangerequestsforuser.md) | read |  |
| [Retrieves Pending Change Requests In Configured Environments](actions/getpendingchangerequestsforuser.md) | read | Retrieves pending change requests in configured environments from Unleash. |

### Returns The List Of Permissions For The Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Returns The List Of Permissions For The Service Account.](actions/getserviceaccountpermissions.md) | read | Retrieves the list of permissions for the service account from Unleash. |

### Revive Project

| Action | Operation | Description |
| --- | --- | --- |
| [Revive Project](actions/reviveproject.md) | create | Revives a project in Unleash. |

### Revives A Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Revives A Feature](actions/revivefeature.md) | create | Revives a feature in Unleash. |

### Revives A List Of Features

| Action | Operation | Description |
| --- | --- | --- |
| [Revives A List Of Features](actions/revivefeatures.md) | create | Revives a list of features in Unleash. |

### Search And Filter Features

| Action | Operation | Description |
| --- | --- | --- |
| [Search And Filter Features](actions/get-api-admin-search-features.md) | read | Searches and filter features in Unleash. |

### Search For Events

| Action | Operation | Description |
| --- | --- | --- |
| [Search For Events](actions/searchevents.md) | read | Searches for events in Unleash. |

### Search Users

| Action | Operation | Description |
| --- | --- | --- |
| [Search Users](actions/searchusers.md) | read | Searches users in Unleash. |

### Send Custom Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Send Custom Metrics](actions/clientcustommetrics.md) | create | Sends custom metrics in Unleash. |

### Send Metrics In Bulk

| Action | Operation | Description |
| --- | --- | --- |
| [Send Metrics In Bulk](actions/clientbulkmetrics.md) | create | Sends metrics in bulk in Unleash. |

### Send Unleash Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Send Unleash Feedback](actions/createfeedback.md) | create | Sends feedback in Unleash. |

### Set A New Unleash License.

| Action | Operation | Description |
| --- | --- | --- |
| [Set A New Unleash License.](actions/updatelicense.md) | create | Sets a new license in Unleash. |

### Set Environment Default Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Set Environment Default Strategy](actions/adddefaultstrategytoprojectenvironment.md) | create | Sets environment-default strategy in Unleash. |

### Set Oidc Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Set Oidc Settings](actions/setoidcsettings.md) | create | Sets OIDC settings in Unleash. |

### Set Scim Settings.

| Action | Operation | Description |
| --- | --- | --- |
| [Set Scim Settings.](actions/setscimsettings.md) | create | Sets SCIM settings in Unleash. |

### Set Strategy Sort Order

| Action | Operation | Description |
| --- | --- | --- |
| [Set Strategy Sort Order](actions/setstrategysortorder.md) | create | Sets strategy sort order in Unleash. |

### Set Users And Groups To Roles In The Current Project

| Action | Operation | Description |
| --- | --- | --- |
| [Set Users And Groups To Roles In The Current Project](actions/setprojectaccess.md) | update | Sets users and groups to roles in the current project in Unleash. |

### Sets Allowed Cors Origins

| Action | Operation | Description |
| --- | --- | --- |
| [Sets Allowed Cors Origins](actions/setcors.md) | create | Sets allowed CORS origins in Unleash. |

### Sets Roles For Group

| Action | Operation | Description |
| --- | --- | --- |
| [Sets Roles For Group](actions/setrolesforgroup.md) | update | Sets roles for group in Unleash. |

### Sets Roles For User

| Action | Operation | Description |
| --- | --- | --- |
| [Sets Roles For User](actions/setrolesforuser.md) | update | Sets roles for user in Unleash. |

### Start A Release Plan Milestone.

| Action | Operation | Description |
| --- | --- | --- |
| [Start A Release Plan Milestone.](actions/oldstartmilestone.md) | create |  |
| [Start A Release Plan Milestone.](actions/startmilestone.md) | create | Starts a release plan milestone in Unleash. |

### Submit Signup Data.

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Signup Data.](actions/submitsignupdata.md) | create | Submits signup data to Unleash. |

### This Endpoint Fetches The Requested Approvers Of A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Fetches The Requested Approvers Of A Change Request](actions/getchangerequestapprovers.md) | read | Retrieves change request approvers from Unleash. |

### This Endpoint Will Add A Comment To A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Will Add A Comment To A Change Request](actions/addchangerequestcomment.md) | create | Adds a comment to a change request in Unleash. |

### This Endpoint Will Return Users Available To Review/approve This Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Will Return Users Available To Review/Approve This Change Request](actions/getavailablechangerequestreviewers.md) | read | Retrieves available change request reviewers from Unleash. |

### This Endpoint Will Update The Custom Title Of A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Will Update The Custom Title Of A Change Request](actions/updatechangerequesttitle.md) | update | Updates a change request title in Unleash. |

### This Endpoint Will Update The Reviewers Of A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Will Update The Reviewers Of A Change Request](actions/addchangerequestreviewers.md) | update | Updates change request reviewers in Unleash. |

### This Endpoint Will Update The State Of A Change Request

| Action | Operation | Description |
| --- | --- | --- |
| [This Endpoint Will Update The State Of A Change Request](actions/updatechangerequeststate.md) | update | Updates a change request state in Unleash. |

### Toggle The Environment With `name` Off

| Action | Operation | Description |
| --- | --- | --- |
| [Toggle The Environment With `Name` Off](actions/toggleenvironmentoff.md) | create | Disables the named environment in Unleash. |

### Toggle The Environment With `name` On

| Action | Operation | Description |
| --- | --- | --- |
| [Toggle The Environment With `Name` On](actions/toggleenvironmenton.md) | create | Enables the named environment in Unleash. |

### Update A Banner.

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Banner.](actions/updatebanner.md) | update | Updates a banner in Unleash. |

### Update A Feature Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Feature Flag](actions/updatefeature.md) | update | Updates a feature flag in Unleash. |

### Update A Group

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Group](actions/updategroup.md) | update | Updates a group in Unleash. |

### Update A Public Signup Token

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Public Signup Token](actions/updatepublicsignuptoken.md) | update | Updates a public signup token in Unleash. |

### Update A Role

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Role](actions/updaterole.md) | update | Updates a role in Unleash. |

### Update A Service Account.

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Service Account.](actions/updateserviceaccount.md) | update | Updates a service account in Unleash. |

### Update A Strategy

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Strategy](actions/updatefeaturestrategy.md) | update | Updates a strategy in Unleash. |

### Update A Strategy Type

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Strategy Type](actions/put-api-admin-strategies-name.md) | update | Updates a strategy type in Unleash. |

### Update A Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [Update A Tag Type](actions/updatetagtype.md) | update | Updates a tag type in Unleash. |

### Update A User

| Action | Operation | Description |
| --- | --- | --- |
| [Update A User](actions/updateuser.md) | update | Updates a user in Unleash. |

### Update An Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Update An Addon](actions/updateaddon.md) | update | Updates an addon in Unleash. |

### Update An Existing Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Update An Existing Context Field](actions/updatecontextfield.md) | update | Updates an existing context field in Unleash. |

### Update Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Update Api Token](actions/updateapitoken.md) | update | Updates an API token in Unleash. |

### Update Environment Sort Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Update Environment Sort Orders](actions/updatesortorder.md) | update | Updates an environment sort orders in Unleash. |

### Update Feature Type Lifetime

| Action | Operation | Description |
| --- | --- | --- |
| [Update Feature Type Lifetime](actions/put-api-admin-feature-types-id-lifetime.md) | update | Updates a feature type lifetime in Unleash. |

### Update Project

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project](actions/updateproject.md) | update | Updates a project in Unleash. |

### Update Project Enterprise Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Enterprise Settings](actions/updateprojectenterprisesettings.md) | update | Updates a project enterprise settings in Unleash. |

### Update Saml Auth Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Saml Auth Settings](actions/setsamlsettings.md) | create | Updates a SAML auth settings in Unleash. |

### Update Segment By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Update Segment By Id](actions/updatesegment.md) | update | Updates a segment by id in Unleash. |

### Update Simple Auth Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Simple Auth Settings](actions/setsimplesettings.md) | create | Updates a Simple auth settings in Unleash. |

### Update Splash Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Splash Settings](actions/updatesplashsettings.md) | create | Updates a splash settings in Unleash. |

### Update Strategy Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Update Strategy Segments](actions/post-api-admin-segments-strategies.md) | create | Updates a strategy segments in Unleash. |

### Update Unleash Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Update Unleash Feedback](actions/updatefeedback.md) | update | Updates feedback in Unleash. |

### Updates A Release Template By Its Id.

| Action | Operation | Description |
| --- | --- | --- |
| [Updates A Release Template By Its Id.](actions/updatereleasetemplate.md) | update | Updates a release template by its id in Unleash. |

### Updates A Strategy Attached To A Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Updates A Strategy Attached To A Milestone](actions/put-api-admin-release-plan-templates-templateid-milestones-milestoneid-strategies-strategy.md) | update | Updates a strategy attached to a milestone in Unleash. |

### Updates An Environment By Name

| Action | Operation | Description |
| --- | --- | --- |
| [Updates An Environment By Name](actions/updateenvironment.md) | update | Updates an environment by name in Unleash. |

### Updates Change Request Configuration For An Environment In The Project

| Action | Operation | Description |
| --- | --- | --- |
| [Updates Change Request Configuration For An Environment In The Project](actions/updateprojectchangerequestconfig.md) | update | Updates change request configuration for an environment in the project in Unleash. |

### Updates Existing Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Updates Existing Milestone](actions/updatereleasetemplatemilestone.md) | update | Updates an existing milestone in Unleash. |

### Updates Multiple Tags For A Feature.

| Action | Operation | Description |
| --- | --- | --- |
| [Updates Multiple Tags For A Feature.](actions/put-api-admin-features-featurename-tags.md) | update | Updates multiple tags for a feature in Unleash. |

### Validate A Context Field

| Action | Operation | Description |
| --- | --- | --- |
| [Validate A Context Field](actions/validatecontextfieldname.md) | create | Validates a context field in Unleash. |

### Validate A Feature Flag Name.

| Action | Operation | Description |
| --- | --- | --- |
| [Validate A Feature Flag Name.](actions/post-api-admin-features-validate.md) | create | Validates a feature flag name in Unleash. |

### Validate A Role

| Action | Operation | Description |
| --- | --- | --- |
| [Validate A Role](actions/validaterole.md) | create | Validates a role in Unleash. |

### Validate A Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [Validate A Tag Type](actions/validatetagtype.md) | create | Validates a tag type in Unleash. |

### Validate Constraint

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Constraint](actions/validateconstraint.md) | create | Validates a constraint in Unleash. |

### Validate Feature Import Data

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Feature Import Data](actions/post-api-admin-features-batch-validate.md) | create | Validates a feature import data in Unleash. |

### Validate Password For A User

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Password For A User](actions/validateuserpassword.md) | create | Validates password for a user in Unleash. |

### Validate Project Id

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Project Id](actions/validateproject.md) | create | Validates a project ID in Unleash. |

### Validate Signup Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Signup Token](actions/validatepublicsignuptoken.md) | read | Validates signup token in Unleash. |

### Validates A Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validates A Token](actions/validatetoken.md) | read | Validates a token in Unleash. |

### Validates Archive Features

| Action | Operation | Description |
| --- | --- | --- |
| [Validates Archive Features](actions/validatearchivefeatures.md) | create | Validates an archive features in Unleash. |

### Validates If A Segment Name Exists

| Action | Operation | Description |
| --- | --- | --- |
| [Validates If A Segment Name Exists](actions/validatesegment.md) | create | Validates if a segment name exists in Unleash. |

### Validates If An Environment Name Exists

| Action | Operation | Description |
| --- | --- | --- |
| [Validates If An Environment Name Exists](actions/validateenvironmentname.md) | create | Validates if an environment name exists in Unleash. |

### Validates Password

| Action | Operation | Description |
| --- | --- | --- |
| [Validates Password](actions/validatepassword.md) | create | Validates a password in Unleash. |

### Validates The Unleash License.

| Action | Operation | Description |
| --- | --- | --- |
| [Validates The Unleash License.](actions/checklicense.md) | read | Validates the license in Unleash. |

