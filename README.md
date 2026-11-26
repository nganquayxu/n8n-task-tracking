# Slack Dev Request Tracker (n8n)

Turn Slack messages into tracked tasks with **emoji reactions**. React to a message, and an n8n workflow creates a row in a **Slack List**, posts the task in a channel, keeps the status in sync when people react again, and sends a **daily report** (a DM to each person plus one shared post).

No forms and no extra app: people keep working in Slack.

## What people do in Slack

| Reaction | What happens |
| --- | --- |
| 🎯 `:dart:` on a message | Creates a task in the List from that message. The person who reacted becomes the assignee, the message author the requester. The bot replies in the thread and posts a "New dev request" message in the tracking channel. |
| ✅ `:white_check_mark:` on the original message or on the bot's post | Marks the task completed and notifies the requester in the thread. |
| Remove ✅ | Reopens the task. |
| 📌 `:pushpin:` | Sets the task status to **Waiting for review**. |
| Remove 📌 | Puts it back in progress (silently). |

Every night the workflow also reads the List and posts a daily report: what was **done today**, **not done yet**, **overdue**, and **waiting for review**, grouped by person.

## Map of the workflow

```mermaid
flowchart TD
    TR["Slack Trigger<br/>reaction_added / reaction_removed"] --> CF["Config<br/>list, channel and column IDs"]
    CF --> RT{"Route by Emoji"}

    RT -- "🎯 start" --> GM["Get Message"]
    GM --> GP["Get Permalink"]
    GP --> BT["Build Task"]
    BT --> CL["Create List Item<br/>Slack Lists API"]
    CL --> BL["Build Links"]
    BL --> RP["Reply In Thread"]
    RP --> PD["Post Dev Request<br/>in the tracking channel"]

    RT -- "✅ done / ✅ removed<br/>📌 pin / 📌 removed" --> GR["Get Reacted Msg"]
    GR --> FT["Find Task<br/>list items"]
    FT --> MT["Match Task"]
    MT --> VD{"Valid?"}
    VD -- "yes" --> UL["Update List Item"]
    UL --> CC["Check Complete"]
    CC --> NF{"Notify?"}
    NF -- "yes" --> NR["Notify Requester<br/>in the thread"]
```

```mermaid
flowchart LR
    D["Daily 8PM<br/>cron 0 20 * * *"] --> CD["Config (Daily)"]
    CD --> LI["List Items<br/>read the whole List"]
    LI --> BR["Build Reports<br/>done / not done / overdue / waiting"]
    BR --> SR["Send Report"]
    SR --> DM["DM to each assignee"]
    SR --> CH["One shared post in the report channel"]
```

## How it works

1. **Slack Trigger** receives reaction events from your workspace.
2. **Config** holds the IDs the rest of the flow needs (see the table below). The daily branch has its own **Config (Daily)** node.
3. **Route by Emoji** sends 🎯 to the "create task" branch and ✅ / 📌 (added or removed) to the "update task" branch. Any other reaction is ignored.
4. **Create task.** The workflow reads the reacted message, gets its permalink, builds the title (first line of the message) and the description (the message plus a link to the original), and creates a List item through the Slack Lists API. It then replies in the thread and posts the task in the tracking channel with links to both the task and the original message.
5. **Update task.** The workflow finds the reacted message, looks up the matching List item (the bot's own post carries the record id, the original message is matched by its permalink), and checks that the change is valid. With `onlyAssigneeCanComplete` on, only the assignee can complete a task. It then updates the checkbox or the status and tells the requester in the thread.
6. **Daily report.** Subtasks inherit assignee, due date and review status from their parent. A parent counts as one task only when it and all its subtasks belong to the same person and are done. "Done today" is every task completed since the previous report, however it was ticked, because the List does not expose a completion time. The workflow keeps the previous completed set in n8n's workflow static data.

## Files

| File | Role |
| --- | --- |
| `workflows/Slack Dev Request Tracker.json` | The whole workflow: reaction handling and the daily report. |
| `workflows/Get Slack List Column IDs.json` | Small helper you run by hand once. It reads a few rows of your Slack List so you can copy the column and option IDs for the Config nodes. |

Credentials, IDs, names and stored run data were removed from this export. What you will see instead:

- Empty credential slots (`"id": ""`) named `Slack bot account` and `Slack OAuth2 account`.
- Placeholders such as `YOUR_SLACK_LIST_ID`.

## Setup

### 1. Create the Slack List

Create a Slack List with these columns:

| Column | Type | Note |
| --- | --- | --- |
| Title | Text | |
| Description | Text | Holds the link to the original message. |
| Assignee | Person | Default column `Col01` |
| Completed | Checkbox | Default column `Col00` |
| Due date | Date | Default column `Col02` |
| Status | Select | Add an option called **Waiting for review**. |

### 2. Create the Slack bot

1. Go to https://api.slack.com/apps and click **Create New App** → **From scratch**.
2. Under **OAuth & Permissions** → **Bot Token Scopes**, add the scopes that match the API calls in the workflow:
   - `reactions:read` for reaction events and `reactions.get`.
   - `channels:history` (and `groups:history` for private channels) for `conversations.history`.
   - `chat:write` to post the replies, the tracking post and the reports.
   - `lists:read` and `lists:write` for the Slack Lists API.

   If Slack answers `missing_scope`, add the scope it names.
3. **Install to Workspace** and copy the **Bot User OAuth Token** (`xoxb-...`).
4. Invite the bot to the channels where people will react: type `/invite @your-bot-name`.
5. In n8n, create a **Slack API** credential with that token and select it on the Slack nodes.
6. The **Get Permalink** node uses a separate **Slack OAuth2** credential. Create one in n8n for your Slack app and select it there.

### 3. Subscribe to events

1. Import the workflow into n8n and **activate** it.
2. Open the **Slack Trigger** node and copy its production **Request URL**.
3. In your Slack app, open **Event Subscriptions**, switch it on and paste the URL.
4. Under **Subscribe to bot events**, add `reaction_added` and `reaction_removed`.

### 4. Fill in the Config nodes

Edit **Config** and **Config (Daily)** (keep the values the same in both):

| Field | What to put |
| --- | --- |
| `listId` | The ID of your Slack List. |
| `teamId` | Your workspace (team) ID. |
| `channelId` | The channel where "New dev request" posts go. |
| `colTitle`, `colDesc`, `colStatus` | The column IDs of Title, Description and Status. |
| `colAssignee`, `colCompleted`, `colDue` | Default IDs `Col01`, `Col00`, `Col02`, unless yours differ. |
| `waitingOptionId` | The ID of the "Waiting for review" option. |
| `onlyAssigneeCanComplete` | `true` to let only the assignee complete a task. |
| `reportChannelId` | The channel for the shared daily report (Config (Daily) only). |

**Do not know the column or option IDs?** Import `Get Slack List Column IDs.json`, put your List ID in its **List Items** node, select your Slack bot credential and click **Execute workflow**. The response lists the first rows of your List. Read the `column_id` of each field, and the option ID of the Status value, from there. You only need this helper once.

### 5. Test

React with 🎯 to a message in a channel where the bot is present. You should see a new List item, a thread reply and a post in the tracking channel. Then react with ✅ and check that the item is completed.

The daily report runs at 20:00 in the workflow's timezone (`Asia/Singapore` in the export). Change the cron expression in **Daily 8PM** and the timezone in the workflow settings to suit you.

## Security notes

- Keep Slack tokens inside n8n credentials. Never paste a token into a node or a commit.
- Slack IDs (list, team, channel) are not secrets, but they identify your workspace, so check exports before you publish them.
- The workflow stores a small amount of run data (recently completed task IDs and titles) in n8n's workflow static data. That data is not part of this export.

## License

MIT, see [LICENSE](LICENSE).
