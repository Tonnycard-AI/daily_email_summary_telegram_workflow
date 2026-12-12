# Daily Email Summary to Telegram

An n8n workflow that reads your Gmail every morning, picks out the emails that matter, and sends you a short summary on Telegram.

Instead of opening your inbox and sorting through everything, you get one message that tells you what came in, what is important, and what needs your attention.

## What it does

- Runs automatically every day at 8:00 AM (you can change the time)
- Collects the emails from the last 24 hours, leaving out the Promotions and Social tabs
- Uses an AI agent (Google Gemini) to decide which emails are important
- Writes a short summary of each important email, with the action you need to take
- Counts the unimportant emails, such as newsletters and notifications, without listing them
- Sends a short "no new emails" message on quiet days, so you know the workflow ran

## Example report

```
Daily Email Report - 12 December 2026

Important emails (2):
1. Grace Wanjiru - Invoice 1043 due Friday
   Grace sent the invoice for the website work and asked for payment by Friday.
   Action: Pay the invoice or ask for more time.

2. Google - Security alert
   A new sign-in was detected on your account from a new device.
   Action: Confirm that it was you.

Other emails: 14 not important (newsletters, promotions, notifications)
```

## How it works

```mermaid
flowchart LR
    A[Schedule Trigger<br/>Every day at 8 AM] --> B[Gmail<br/>Get New Emails]
    B --> C[Code<br/>Prepare Emails]
    C --> D{IF<br/>Any emails?}
    D -- Yes --> E[AI Agent<br/>Email Summary Agent]
    F[Google Gemini<br/>Chat Model] -.-> E
    E --> G[Telegram<br/>Send Report]
    D -- No --> H[Telegram<br/>No emails message]
```

| Node | Type | Purpose |
|------|------|---------|
| Every Day at 8 AM | Schedule Trigger | Starts the workflow once a day |
| Get New Emails | Gmail | Gets up to 50 inbox emails from the last 24 hours |
| Prepare Emails | Code | Combines the emails into one block of text and counts them |
| Any Emails? | IF | Checks whether there is anything to summarize |
| Email Summary Agent | AI Agent | Finds the important emails and writes the report |
| Google Gemini Chat Model | Google Gemini Chat Model | The AI model the agent uses |
| Send Report on Telegram | Telegram | Sends the report to you |
| Send 'No Emails' Message | Telegram | Sends a short note when there are no new emails |

## What you need

- An n8n account or installation (n8n Cloud or self-hosted)
- A Gmail account
- A Google Gemini API key, which you can get from [Google AI Studio](https://aistudio.google.com/)
- A Telegram bot token and your Telegram chat ID (the steps are below)

## Setup

### 1. Import the workflow

In n8n, go to Workflows, choose Import from file, and select `workflow/daily_email_summary_telegram_workflow.json`.

### 2. Create your Telegram bot

1. Open Telegram and send a message to [@BotFather](https://t.me/BotFather).
2. Send `/newbot` and follow the instructions.
3. Copy the bot token that BotFather gives you.
4. Open your new bot and send it any message, for example `/start`. This step is important. A bot cannot message you until you have messaged it first.

### 3. Find your chat ID

Send a message to [@userinfobot](https://t.me/userinfobot). It will reply with your numeric ID. That number is your chat ID.

### 4. Connect your accounts in n8n

| Node | Credential | Notes |
|------|-----------|-------|
| Get New Emails | Gmail OAuth2 | Follow the [n8n Google credentials guide](https://docs.n8n.io/integrations/builtin/credentials/google/) |
| Google Gemini Chat Model | Google Gemini (PaLM) API | Paste your API key |
| Send Report on Telegram | Telegram API | Paste your bot token |
| Send 'No Emails' Message | Telegram API | Use the same Telegram credential |

### 5. Add your chat ID

Open both Telegram nodes and replace `REPLACE_WITH_YOUR_TELEGRAM_CHAT_ID` with your own chat ID.

### 6. Test it

Click Execute Workflow. Within a few seconds you should receive the report on Telegram.

### 7. Turn it on

Switch the workflow to Active. From then on it runs every day on its own.

## Customizing the workflow

| If you want to... | Change this |
|-------------------|-------------|
| Send the report at a different time | Schedule Trigger node, "Trigger at Hour" |
| Use a different timezone | Workflow Settings, Timezone (the default is Africa/Nairobi) |
| Read more or fewer emails | Gmail node, "Limit" (the default is 50) |
| Include promotions and social emails | Gmail node, Search filter. Remove `-category:promotions -category:social` |
| Change what counts as important | AI Agent node, System Message. For example, add VIP senders or keywords like "invoice" |
| Use a different AI model | Replace the Google Gemini Chat Model node with another chat model node and connect it to the agent |
| Get the report in a specific language | Add a line to the System Message. By default the agent replies in the language most of your emails use |

## Limitations

- The agent reads the sender, subject and a short preview of each email, not the full message. Summaries of long emails will be brief.
- Telegram messages are limited to 4096 characters. The agent is told to stay under 3500.
- AI summaries can contain mistakes. Open the original email whenever something is important.

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| Telegram error: `chat not found` | Send `/start` to your bot first, then check that the chat ID is correct |
| Gmail connection fails | Reconnect the Gmail credential. If you self-host n8n, make sure the Gmail API is enabled in your Google Cloud project |
| The report always says there are no emails | Check the Gmail search filter, and make sure your emails arrive in the Primary inbox |
| The workflow does not run by itself | Make sure it is switched to Active |
| Gemini returns an error | Check your API key and the model name in the Gemini node |

## Ideas for the future

- [ ] Read the full email body for better summaries
- [ ] Add a Gmail label to important emails
- [ ] Add Telegram buttons that open each email
- [ ] Save each daily report to Google Sheets

## Security and privacy

- The workflow file in this repository contains no API keys or tokens. Your credentials stay inside n8n.
- Never publish your bot token, API keys or chat ID in a public repository.
- Your email details are sent to the Gemini API to be summarized. If your inbox holds confidential information, make sure you are comfortable with that before using this workflow.

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

Tonnycard, AI Automation Specialist at TCO
