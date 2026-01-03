# DoorDash Monthly Spending Tracker

An automated n8n workflow that tracks your monthly DoorDash spending by analyzing order confirmation emails and sending you a summary via Telegram.

## Overview

This workflow automatically:
1. Searches your Gmail for DoorDash order confirmation emails
2. Extracts the total amount from each order
3. Calculates your total monthly spending
4. Sends you a Telegram notification with the results

## Features

- **Automated Monthly Reports**: Runs automatically on the 30th of each month
- **On-Demand Queries**: Trigger manually via Telegram command `/doordash`
- **Secure**: Uses OAuth2 for Gmail access and Telegram Bot API
- **Accurate**: Extracts totals in CAD currency format

## Workflow Components

### Triggers

1. **Schedule Trigger**: Automatically runs on the 30th day of each month
2. **Telegram Trigger**: Responds to `/doordash` command from authorized users

### Processing Nodes

1. **Get Many Messages** (Gmail)
   - Searches for emails from `no-reply@doordash.com` with "Order Confirmation"
   - Filters emails from the current month
   
2. **Loop Over Items**
   - Processes each email individually using batch processing

3. **Code in JavaScript**
   - Extracts the total amount using regex: `Total:\s*CA\$(\d+\.\d+)`
   - Converts amounts to cents for accurate calculation
   - Returns formatted dollar amounts

4. **Summarize**
   - Aggregates all individual order totals
   - Calculates the sum of all orders for the month

5. **If** (Conditional)
   - Validates Telegram trigger requests
   - Ensures commands are from authorized user (Rishabh)
   - Checks for exact `/doordash` command

6. **Send a Text Message** (Telegram)
   - Sends formatted message: "Your doordash total for the month is $XX.XX"

## Prerequisites

- n8n instance (self-hosted or cloud)
- Gmail account with API access
- Telegram Bot (obtain token from [@BotFather](https://t.me/botfather))
- Telegram chat ID for notifications

## Setup Instructions

### 1. Gmail Configuration

1. Enable Gmail API in Google Cloud Console
2. Create OAuth2 credentials
3. Configure credentials in n8n:
   - Name: "Gmail account"
   - Type: Gmail OAuth2

### 2. Telegram Configuration

1. Create a Telegram bot via [@BotFather](https://t.me/botfather)
2. Get your bot token
3. Get your chat ID (use [@userinfobot](https://t.me/userinfobot))
4. Configure credentials in n8n:
   - Name: "Telegram account"
   - Type: Telegram API

### 3. Import Workflow

1. Copy the JSON configuration
2. In n8n, go to Workflows → Import from File/URL
3. Paste the JSON content
4. Update credentials with your own IDs

### 4. Customize (Optional)

- Modify the schedule trigger day (currently set to 30th)
- Change the authorized Telegram user name
- Adjust the email search query if needed
- Modify currency format if not using CAD

## Usage

### Automatic Monthly Report
The workflow automatically runs on the 30th of each month and sends a Telegram message with your total DoorDash spending.

### Manual Trigger
Send `/doordash` command to your Telegram bot to get an immediate report for the current month.

## Data Extraction Logic

The workflow uses a regex pattern to extract totals from DoorDash confirmation emails:

```javascript
const match = html.match(/Total:\s*CA\$(\d+\.\d+)/);
```

## Screenshot

![doordash_telegram](telegram_doordash.png)