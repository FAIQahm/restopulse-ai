# N8N Workflows

This folder contains all n8n workflow projects for the RestoPulse AI restaurant automation system.

## 📁 Folder Structure

```
N8N workflows/
├── whatsapp-workflow/          # WhatsApp integration workflow
│   ├── 🟡 Workflow combined for whatsapp (1).json
│   └── README.md
└── website-workflow/           # Website chat integration workflow
    ├── 🟡 Workflow for combined website.json
    └── README.md
```

## 📋 Available Workflows

### 1. WhatsApp Workflow
**Location:** `whatsapp-workflow/`

Handles customer interactions through WhatsApp, including:
- 📱 Text and voice message processing
- 🍔 Order placement and management
- ✏️ Order modifications
- ❌ Order cancellations
- 📊 Order status tracking
- 📝 Complaint handling
- 💬 General customer service

**Key Technologies:**
- Twilio WhatsApp API
- OpenAI GPT-5 & Whisper
- Google Sheets
- Gmail API

### 2. Website Chat Workflow
**Location:** `website-workflow/`

Enables the same functionality through a website chat widget:
- 💻 Embeddable chat interface
- 🤖 Same AI agent as WhatsApp
- 🔄 Unified order management
- 🌐 Any website integration

**Demo:** [https://chaman.bolt.host/](https://chaman.bolt.host/)

## 🚀 Getting Started

### Prerequisites
1. n8n instance (self-hosted or cloud)
2. API credentials for:
   - OpenAI (GPT-5 and Whisper)
   - Twilio (for WhatsApp workflow)
   - Google Sheets
   - Gmail

### Installation Steps

1. **Import Workflows**
   - Open your n8n instance
   - Go to Workflows → Import from File
   - Select the JSON file from the desired workflow folder

2. **Configure Credentials**
   - Add all required API credentials in n8n
   - Update credential references in imported workflows

3. **Update Webhook URLs**
   - Copy your n8n webhook URLs
   - Update Twilio webhook settings (for WhatsApp)
   - Update website chat widget configuration (for website)

4. **Configure Google Sheets**
   - Create or connect to your Google Sheets database
   - Ensure sheets have correct structure (see main README.md)
   - Update sheet IDs in workflow nodes

5. **Test & Deploy**
   - Activate the workflows
   - Send test messages
   - Monitor execution logs
   - Adjust configurations as needed

## 🔧 Workflow Components

Each workflow consists of:

### Core Nodes
- **Webhook Trigger** - Receives incoming messages
- **AI Agent (OpenAI)** - Processes customer requests
- **Intent Detection** - Routes to appropriate handlers
- **Google Sheets Operations** - Database interactions
- **Response Sender** - Sends replies to customers

### Custom Code Nodes
These JavaScript/Python snippets handle specific logic:
- Message data extraction
- Shop status validation
- Order parsing and validation
- Inventory checking
- Complaint categorization

### AI Prompts
Specialized prompts for different intents:
- Order placement agent
- Modification agent
- Cancellation agent
- Complaint handling agent
- Status inquiry agent

## 📊 Database Structure

All workflows use Google Sheets as the database with these tabs:
- **Menu** - Item catalog with prices
- **Inventory** - Stock status and availability
- **Orders** - All order transactions
- **System_Config** - Shop settings
- **Riders** - Delivery rider management
- **Complaints** - Customer issue tracking
- **Feedback** - Customer reviews

## 🔄 Multi-Channel Architecture

Both workflows share the same backend logic:

```
┌─────────────────────────────────────────────────────────┐
│                   INPUT CHANNELS                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│   📱 WhatsApp          💻 Website Chat                  │
│   (Twilio)             (Chat Widget)                    │
│       │                      │                          │
│       └──────────────────────┤                          │
│                              ▼                          │
│                    ┌─────────────────┐                  │
│                    │  n8n WORKFLOWS  │                  │
│                    │  (Unified Logic)│                  │
│                    └────────┬────────┘                  │
│                             ▼                           │
│                    ┌─────────────────┐                  │
│                    │  GOOGLE SHEETS  │                  │
│                    │   (Database)    │                  │
│                    └─────────────────┘                  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## 🆘 Troubleshooting

### Common Issues

**Workflow not triggering:**
- Check webhook URLs are correctly configured
- Verify credentials are active
- Check n8n logs for errors

**AI responses not working:**
- Verify OpenAI API key is valid
- Check API quota and limits
- Review prompt configurations

**Database errors:**
- Confirm Google Sheets permissions
- Verify sheet structure matches expected format
- Check for correct sheet IDs

**Message delivery failures:**
- Verify Twilio credentials (WhatsApp)
- Check Gmail API permissions
- Review rate limits

## 📚 Additional Resources

- **Main Documentation:** See root README.md for complete system architecture
- **Workflow Details:** Check individual workflow README files
- **n8n Documentation:** [https://docs.n8n.io](https://docs.n8n.io)
- **Demo Video:** See `docs/Demo_video_link.md`

## 🤝 Contributing

When adding new n8n workflows:

1. Create a new folder under `N8N workflows/`
2. Add the workflow JSON file(s)
3. Create a README.md documenting the workflow
4. Update this main README with the new workflow information
5. Test thoroughly before committing

## 📝 Notes

- Workflows are exported from n8n with all node configurations
- Credentials are NOT included in exports for security
- Custom code nodes preserve all logic
- Webhook URLs need to be updated after import

---

For questions or issues, refer to the main project documentation or contact the maintainers.
