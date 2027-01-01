##AI E-Commerce Support Triage

An n8n workflow that reads incoming customer support emails for an online store, works out what the customer needs, finds their order, and sends each case to the right place automatically.

##The problem

Seller inboxes mix everything together: "where is my order?", refund requests, order changes, and urgent complaints. Reading and sorting every email by hand is slow, and urgent cases get buried under routine ones.

##What it does

A new customer email arrives in Gmail.
AI reads the email and classifies the intent: order status, refund/return, order change, or urgent.
The workflow looks up the order in Google Sheets using the order ID from the email.
Based on the intent, it routes the case: order status gets a reply draft in Gmail, refund/return is logged in a Google Sheet, order change and urgent cases alert the team on Slack so a human sees them first.

##Tools used

n8n, AI model via OpenRouter, Gmail, Google Sheets, Slack.

##Demo 

Built and tested on demo data (dummy orders and test emails — no real customer data).
