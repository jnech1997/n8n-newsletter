# n8n Daily News Briefing Workflow

This repository contains the JSON for an n8n workflow that automatically fetches the latest news from multiple RSS feeds, formats it into a clean HTML email, and sends it out as a daily morning briefing.

## Overview

The workflow is designed to run on a schedule, providing a consolidated summary of news from various sources directly to your inbox. It's a great example of how to use n8n for content aggregation and automated reporting.

## Features

- **Scheduled Trigger**: Runs automatically every morning at 7 AM.
- **Multi-Source Aggregation**: Fetches news from Fox News, BBC News, and NPR RSS feeds.
- **Data Enrichment**: Tags each news item with its source for easy identification.
- **Content Curation**: Sorts articles by publication date and limits the digest to the 10 most recent articles from each source.
- **Dynamic HTML Generation**: Builds a well-formatted and styled HTML email body to present the news in a readable format.
- **Automated Emailing**: Sends the final news briefing to a specified recipient.

## Workflow Breakdown

The workflow consists of the following nodes:

1.  **7AM Trigger (Cron)**: Kicks off the workflow every day at 7:00 AM.
2.  **RSS Feed Nodes (NPR, Fox, BBC)**: Three separate `rssFeedRead` nodes run in parallel to fetch the latest articles from each news source's public RSS feed.
3.  **Tag Nodes (Set)**: Each feed's output is passed to a `Set` node, which adds a `source` field (e.g., "NPR", "Fox News") to each article. This is used for grouping later.
4.  **Merge Nodes**: The tagged articles from all sources are combined into a single stream of data.
5.  **Code in JavaScript (Code)**: This node performs two key functions:
    - It groups all articles by their `source`.
    - It sorts the articles within each group from newest to oldest and keeps only the top 10. This ensures the email is not overly long.
6.  **Build Email (Function)**: This node receives the curated list of articles and generates a complete HTML document. It loops through each source and its articles to create distinct sections in the email body.
7.  **Send Email (Email Send)**: The final node takes the generated HTML and sends it as an email.

## Setup

To use this workflow in your n8n instance:

1.  **Import the Workflow**: Copy the contents of `newsletter.json` and paste it into the n8n editor canvas.
2.  **Configure Email Node**:
    - Select the **"Send Email"** node.
    - In the "From Email" and "To Email" fields, enter the sender and recipient email addresses.
    - Set up your SMTP credentials in the "Credentials" section. If you don't have one, you'll need to create a new credential for your email provider (e.g., Gmail, SendGrid, etc.).
3.  **Activate the Workflow**: Save the changes and activate the workflow using the toggle at the top right of the n8n canvas.

Your automated news briefing will now be sent every morning! You can also run the workflow manually at any time by clicking "Execute Workflow".
