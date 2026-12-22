# LinkedIn Ads Reports Universal API Authentication

Every LinkedIn Ads Reports API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which LinkedIn Ads Reports connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your LinkedIn Ads Reports connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [LinkedIn Ads Reports action](README.md#actions-19) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when LinkedIn Ads Reports has a default connection or only one valid connection.
