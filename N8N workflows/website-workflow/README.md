# Website Chat Workflow Project

This folder contains the n8n workflow for website chat integration with RestoPulse AI.

## Files

- `🟡 Workflow for combined website.json` - Main n8n workflow configuration for website chat

## Description

This workflow enables the same AI-powered ordering system through a website chat widget, including:
- Customer order placement via website
- Real-time chat interactions
- Order modifications and cancellations
- Order status inquiries
- Menu browsing and recommendations
- Complaint handling

## Key Features

- **Unified AI Agent** - Same conversational logic as WhatsApp workflow
- **Embeddable Widget** - Can be integrated into any restaurant website
- **Real-time Processing** - Instant responses to customer queries
- **Cross-channel Consistency** - Orders managed in same Google Sheets database

## Integration Points

- **Website Chat Widget** - Receives customer messages
- **n8n Webhook** - Unified entry point for website messages
- **OpenAI GPT-5** - Powers conversational AI
- **Google Sheets** - Database for orders, menu, inventory
- **Gmail API** - Sends notifications to kitchen staff

## Demo

A live demo is available at: [https://chaman.bolt.host/](https://chaman.bolt.host/)

## Setup

1. Import the JSON file into your n8n instance
2. Configure credentials for:
   - OpenAI
   - Google Sheets
   - Gmail
3. Update webhook URL in your website chat widget
4. Configure CORS settings if needed
5. Test the integration on your website

## Architecture

```
Website Chat Widget → n8n Webhook → AI Agent → Google Sheets
                                  ↓
                            Customer Response
```

## Related Documentation

See main README.md for complete system architecture and multi-channel integration details.
