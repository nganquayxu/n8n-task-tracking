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

## What the bot posts

**1. New dev request.** When someone reacts with 🎯, the bot posts in the tracking channel:

![Sample new dev request](docs/sample-new-request.png)

**2. Reply in the thread.** It also tells the assignee and the requester in the thread of the original message:

![Sample thread reply when a task starts](docs/sample-task-started.png)

**3. Task completed.** When the task is ticked ✅, the requester is notified in the thread:

![Sample message when a task is completed](docs/sample-task-completed.png)

Reopening a task (removing ✅) and the 📌 review status post a similar one-line message.

**4. Daily report.** Every day at 20:00 it posts a report, and each person also gets a DM with their tasks due today:

![Sample daily report](docs/sample-daily-report.png)

*All samples use made-up names and tasks.*

## Map of the workflow

![Workflow map](docs/workflow-map-cards.png)

## How it works

- **Reactions are the interface.** The Slack Trigger receives `reaction_added` and `reaction_removed`. **Route by Emoji** sends 🎯 to "create task" and ✅ / 📌 to "update task". Other reactions are ignored.
- **Create.** The reacted message becomes a Slack List row (title = first line, description = the text plus a link to the original). The bot replies in the thread and posts the task in the tracking channel.
- **Update.** The workflow finds the matching row, checks the change is allowed, updates the checkbox or status, and tells the requester in the thread.
- **Daily report.** Every day at 20:00 it reads the List and sends each person a DM, plus one shared post: done today, not done yet, overdue, waiting for review.
- **Config nodes** (`Config`, `Config (Daily)`) hold all IDs, so you never edit the logic.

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
