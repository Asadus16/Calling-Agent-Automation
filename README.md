# n8n Calling Agent Automation

An intelligent n8n workflow that automates phone calls using Retell AI, integrates with GoHighLevel CRM, and manages both inbound and outbound call scenarios with AI-powered conversation handling and automatic lead processing.

## Features

- 🤖 **AI-Powered Conversations** - Uses Retell AI for natural phone conversations
- 📞 **Dual Call Handling** - Supports both inbound and outbound call automation
- 📊 **CRM Integration** - Seamless GoHighLevel integration for lead management
- 🎯 **Smart Call Routing** - Automatic call outcome classification and pipeline management
- 📝 **Call Analytics** - Detailed call transcription and outcome analysis
- 💬 **SMS Follow-up** - Automated Twilio SMS notifications for appointments
- 🔄 **Lead Processing** - Automatic contact creation and opportunity management
- 📈 **Pipeline Automation** - Smart lead categorization based on call outcomes

## Architecture Overview

The workflow consists of two main paths:

### Outbound Calls
**Webhook** → **Lead Retrieval** → **Retell AI Call** → **Outcome Processing** → **CRM Updates**

### Inbound Calls  
**Webhook** → **Call Processing** → **Contact Extraction** → **CRM Creation** → **Pipeline Management**

## Prerequisites

Before using this automation, ensure you have:

- n8n instance (self-hosted or cloud)
- **Retell AI account** with configured agents
- **GoHighLevel CRM** with API access
- **Twilio account** for SMS functionality
- **OpenAI API** for contact data extraction

## Installation

1. **Download the workflow**
   ```bash
   # Clone or download the workflow JSON file
   ```

2. **Import into n8n**
   - Open your n8n instance
   - Go to Workflows → Import from File
   - Select the `calling-agent-workflow.json` file
   - Click "Import"

3. **Configure credentials**
   - Set up GoHighLevel OAuth2 credentials
   - Add OpenAI API credentials
   - Configure Twilio Basic Auth for SMS
   - Update Retell AI authorization headers

## Configuration

### Required Credentials

You'll need to set up these credential types in n8n:

```
GoHighLevel OAuth2 API - For CRM integration
OpenAI API - For contact data extraction  
Twilio Basic Auth - For SMS messaging
```

### Webhook Endpoints

The workflow creates three webhook endpoints:

| Webhook | Purpose | Path |
|---------|---------|------|
| **Lead Trigger** | Initiates outbound calling | `/ghl-leads` |
| **Outbound Events** | Handles call completion events | `/fastrehabs-logs` |
| **Inbound Events** | Processes incoming calls | `/fastrehabs-inbound` |

### Key Configuration Parameters

Update these values in the workflow nodes:

```javascript
// Retell AI Configuration
const RETELL_AGENT_ID = "agent_your_agent_id_here";
const FROM_NUMBER = "+18883412576";

// GoHighLevel Pipeline
const PIPELINE_ID = "GACOxxxxxxxxx";

// Custom Field IDs (update based on your GHL setup)
const CALL_SUMMARY_FIELD = "3YNd4xxxxxxxxx";
const CALL_OUTCOME_FIELD = "d3d3xxxxxxxxxxxx";
```

## Call Outcomes & Automation

The system automatically categorizes calls and creates opportunities based on outcomes:

### Outbound Call Outcomes
- **Voicemail/IVR Detected** → New Voice Lead + "did not pick up call" tag
- **Appointment Scheduled** → Appointment pipeline stage + SMS confirmation
- **Transferred to Human** → Human transfer stage
- **Follow-Up Needed** → Follow-up stage + "needs follow up" tag
- **Not Interested/Rejected** → Not qualified stage
- **Call Disconnected** → Follow-up needed + tag

### Inbound Call Processing
- **Contact Extraction** → AI extracts name, email, address from conversation
- **Automatic CRM Creation** → Creates contact with "Inbound Call Received" tag
- **Same Outcome Logic** → Applies identical categorization as outbound

## Usage

### Triggering Outbound Calls

Send a POST request to the webhook with lead data:

```json
{
  "id": "contact_id",
  "phone": "+1234567890", 
  "firstNameRaw": "John",
  "email": "john@example.com",
  "customFields": [
    {
      "value": "Roof Repair"
    }
  ]
}
```

### Inbound Call Handling

Calls are automatically processed when they end. The system:
1. Extracts caller information using OpenAI
2. Creates or updates contact in GoHighLevel
3. Categorizes call outcome
4. Sends SMS confirmations for appointments

### Call Data Flow

```
Lead Query (warm lead filter) → 
15-second wait → 
Retell AI call initiation →
Call outcome analysis →
CRM contact updates →
Pipeline opportunity creation →
SMS notifications (if applicable)
```

## Call Outcome Classification

The workflow uses conditional logic to categorize calls:

- **Appointment Scheduled**: Creates opportunity in appointment stage
- **Human Transfer**: Routes to human transfer stage  
- **Follow-up Required**: Tags contact and creates follow-up opportunity
- **Not Qualified**: Moves to not qualified stage
- **Voicemail**: Tags for re-contact

## SMS Integration

Automatic SMS confirmations are sent for scheduled appointments:

```
"Reminder: Your appointment has been scheduled with FastRehabs for [SERVICE] on [DATE] at [LOCATION]. Reply Stop to unsubscribe or 'change' to modify."
```

## Monitoring & Analytics

The workflow provides comprehensive tracking:

- **Call Transcripts** - Full conversation logs via Retell AI
- **Call Duration & Cost** - Detailed usage metrics
- **Outcome Statistics** - Pipeline stage distribution
- **Contact Activity** - Complete interaction history in CRM

## Customization

### Adding New Call Outcomes

1. Add new conditional branches in the "If" nodes
2. Create corresponding opportunity creation nodes
3. Update pipeline stages in GoHighLevel
4. Add appropriate contact tagging

### Modifying AI Extraction

Update the OpenAI prompt in the "AI Agent" node:

```javascript
const systemMessage = `
You are provided with user details and need to extract:
- Name: Full name of the user
- Email: Email address  
- Address: Complete location provided
Format as JSON with these exact keys.
`;
```

### Custom Field Mapping

Update custom field IDs in the GoHighLevel nodes to match your CRM setup.

## Troubleshooting

### Common Issues

**Calls not connecting**
- Verify Retell AI agent configuration
- Check webhook URL accessibility
- Confirm phone number format (+1XXXXXXXXXX)

**CRM integration failures**  
- Validate GoHighLevel OAuth2 credentials
- Check pipeline and stage IDs
- Verify custom field configurations

**SMS not sending**
- Confirm Twilio credentials
- Check from/to number formats
- Verify account balance and permissions

### Debug Mode

Monitor execution in n8n's workflow history. Key checkpoints:

1. Webhook trigger reception
2. Retell AI call initiation response
3. Call outcome classification
4. CRM contact creation/update
5. SMS delivery status

## Best Practices

- Test in development environment first
- Monitor call costs and usage
- Regularly update AI prompts based on conversation quality
- Set up proper error handling and retry logic
- Comply with local telemarketing and privacy regulations

## Support & Monitoring

- Monitor webhook endpoints for connectivity
- Track call success rates and outcomes
- Review conversation transcripts for AI training
- Set up alerts for failed CRM integrations

---

**⚠️ Important**: Remove all sensitive credentials before sharing. Always test thoroughly before production deployment and ensure compliance with telecommunications regulations in your region.