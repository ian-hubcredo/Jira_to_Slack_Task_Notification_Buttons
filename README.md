# HUBCREDO Task Assignment Notification

## Overview

This automation **sends rich Slack notifications whenever a Jira task is created or updated**, with interactive buttons for the assignee to start the task or report a blocker directly from Slack. It listens for Jira events, extracts task details (title, description, priority, due date, assignee), looks up the assignee's Slack ID from a mapping sheet, and posts a formatted message with "Start Task", "Report Blocker", and "View in Jira" buttons. It filters out comment-only updates to avoid notification spam.

## How It Works

```
Jira Trigger (create/update) -> Filter Comment-Only Updates -> Get Issue Details -> Extract Data -> Lookup Slack ID -> Build Message with Buttons -> Post to Slack
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Jira Trigger\nIssue created/updated"] --> B["Filter\nSkip comment-only updates"]
    B --> C["Jira\nGet full issue details"]
    C --> D["Extract Jira Data\nAssignee, title, description, etc."]
    D --> E["Google Sheets\nLookup Slack ID by Jira username"]
    E --> F["Build Slack Message\nWith Start/Blocker/View buttons"]
    F --> G["Slack\nPost to channel"]

    style A fill:#1B3A4B,color:#fff
    style C fill:#2C5F7C,color:#fff
    style D fill:#3D5A80,color:#fff
    style E fill:#4A6D7C,color:#fff
    style G fill:#274C36,color:#fff
```

### Slack Message Features

- Header with task assignment notification
- Assignee mention (tags them in Slack)
- Task title, issue key, priority, and due date
- Full description
- Three interactive buttons:
  - "Start Task" - triggers the Combined Start Blocker Handler workflow
  - "Report Blocker" - opens a blocker form
  - "View in Jira" - links directly to the Jira issue

## Integrations

- **Jira** - Issue creation/update triggers and data retrieval
- **Google Sheets** - Jira username to Slack ID mapping
- **Slack** - Rich notification messages with interactive buttons

## Setup

1. Import `HUBCREDO_Task_Assignment_Notification.json` into your n8n instance.
2. Update credentials for Jira, Google Sheets, and Slack.
3. Create a Google Sheet mapping Jira usernames to Slack IDs.
4. Update the Slack channel ID in the HTTP Request node.
5. Ensure the Combined Start Blocker Handler workflow is active for button functionality.
6. Activate the workflow.
