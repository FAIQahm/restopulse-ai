# WhatsApp Workflow Project

This folder contains the n8n workflow for WhatsApp integration with RestoPulse AI.

## Files

- `🟡 Workflow combined for whatsapp (1).json` - Main n8n workflow configuration for WhatsApp

## Description

This workflow handles customer interactions via WhatsApp, including:
- Order placement and management
- Voice note transcription
- Order modifications and cancellations
- Order status tracking
- Complaint handling
- General customer inquiries

## Key Components Referenced in Workflow

The workflow implementation includes several custom code nodes and prompts:

### JavaScript Nodes
- `EXTRACT_MESSAGE_DATA_TWILIO.js` - Processes incoming WhatsApp messages and voice notes
- `03_SHOP_STATUS_CHECK.js` - Validates shop open/closed status
- `06_PARSE_AI_OUTPUT.js` - Parses AI responses and extracts order data
- `10_STATUS_FIND_ORDER.js` - Looks up order status by customer phone
- `11_COMPLAINT_PARSE.js` - Processes and categorizes customer complaints

### AI Agent Prompts
- `FULL-AI-AGENT-MERGED-PROMPT.md` - Main conversational AI agent for orders
- `CANCEL-AI-AGENT-PROMPT.json` - Specialized agent for order cancellations
- `COMPLAINT-AI-AGENT-PROMPT.json` - Specialized agent for complaint handling

## Integration Points

- **Twilio WhatsApp API** - Receives and sends messages
- **OpenAI GPT-5** - Powers conversational AI
- **OpenAI Whisper** - Transcribes voice notes
- **Google Sheets** - Database for orders, menu, inventory
- **Gmail API** - Sends notifications to kitchen staff

## Setup

1. Import the JSON file into your n8n instance
2. Configure credentials for:
   - Twilio
   - OpenAI
   - Google Sheets
   - Gmail
3. Update webhook URLs
4. Test with your WhatsApp Business number

## Related Documentation

See main README.md for complete system architecture and workflow details.
