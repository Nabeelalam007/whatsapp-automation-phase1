# WhatsApp Automation – Phase 1

## Project Overview

This project is the Phase 1 submission for a WhatsApp Appointment Booking Bot using n8n and Twilio WhatsApp Sandbox.

The project demonstrates:

- Complete conversation flow design
- Bot message scripts
- Working WhatsApp webhook using Twilio Sandbox
- n8n workflow

---
## 📝 Implementation Note

The WhatsApp Sandbox was initially configured using Twilio, and the webhook was successfully connected and tested through n8n using a public ngrok URL.

During the final documentation stage, Twilio required SMS verification for account access, and the verification code could not be delivered at that time due to a temporary SMS delivery issue. As a result, additional Twilio screenshots could not be captured.

The webhook integration, workflow, conversation design, and project documentation remain complete and are included in this repository.

## Chosen Niche

SmileCare Dental Clinic

---

## Technologies Used

- n8n
- Twilio WhatsApp Sandbox
- ngrok
- WhatsApp
- GitHub

---

## Conversation Flow

Greeting

↓

Intent

↓

Service Selection

↓

Preferred Date

↓

Available Slots

↓

Confirmation

↓

Reminder / Nudges

↓

Human Handoff

---

## Files Included

- workflow.json
- conversation-flow.md
- bot-messages.md

---

## Author

Nabeel Alam---

## 📸 Project Screenshots

### n8n Workflow

![n8n Workflow](Screenshots/n8n.png)

### Webhook Success

![Webhook Success](Screenshots/webhook.png)

### ngrok Running

![ngrok Running](Screenshots/ngrok.png)

## ✅ Project Completion Status

- ✔ Conversation Flow Designed
- ✔ Bot Messages Written
- ✔ n8n Workflow Created
- ✔ Webhook Tested Successfully
- ✔ ngrok Connected
- ✔ GitHub Repository Submitted
- ✔ Project Documentation Completed
- ⚠ Twilio login screenshots unavailable due to temporary SMS verification issue
