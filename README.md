# Zaptilo WhatsApp for Zoho Invoice

> Send WhatsApp Business messages from Zoho Invoice — invoice delivery, payment reminders, receipts, recurring-invoice notifications. Free extension for Zoho Marketplace; pay-as-you-go INR pricing via Zaptilo.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zaptilo](https://img.shields.io/badge/powered_by-Zaptilo.ai-d97706)](https://zaptilo.ai)
[![Zoho Marketplace](https://img.shields.io/badge/Zoho-Marketplace-c8202f)](https://marketplace.zoho.com/)

## What it does

| Feature | Where |
|---|---|
| **Send WhatsApp** button | On Customer / Invoice / Estimate / Recurring Invoice records |
| **Conversation history** widget | On Customer and Invoice detail pages |
| **Settings** widget | One-time API token setup |
| **Dashboard** widget | 30-day stats: sent / delivered / failed |
| **Custom Deluge functions** | `sendWhatsAppMessage` and `sendWhatsAppTemplate` callable from any Zoho Invoice workflow |

## Use cases

- Click "Send WhatsApp" on an invoice → customer gets PDF + amount + due date
- Auto-WhatsApp on invoice creation via workflow
- Auto-WhatsApp on payment received
- Daily Deluge job for overdue reminders (7/15/30 days)
- Recurring-invoice notifications when each cycle generates

## Install

### From Zoho Marketplace (recommended)

1. Visit [Zoho Marketplace](https://marketplace.zoho.com/) → search "Zaptilo WhatsApp for Invoice"
2. Click Install → choose your Zoho Invoice org
3. Open Settings widget → paste your Zaptilo API token (free signup at [web.zaptilo.ai](https://web.zaptilo.ai))

### Manual install (developer)

```bash
git clone https://github.com/zaptilo/zaptilo-zoho-invoice-whatsapp.git
cd zaptilo-zoho-invoice-whatsapp
zet validate
zet pack
# Upload zip via Zoho Marketplace partner dashboard
```

## Pricing

**Free** extension. You pay Zaptilo for messages sent (from ₹0.04/msg at volume, INR with GST invoice).

## Sister extensions

- [Zoho CRM](https://github.com/zaptilo/zaptilo-zoho-crm-whatsapp)
- [Zoho Books](https://github.com/zaptilo/zaptilo-zoho-books-whatsapp)
- [Zoho Desk](https://github.com/zaptilo/zaptilo-zoho-desk-whatsapp)
- [Zoho Recruit](https://github.com/zaptilo/zaptilo-zoho-recruit-whatsapp)
- [Zoho People](https://github.com/zaptilo/zaptilo-zoho-people-whatsapp)

## Support

- Plugin docs: <https://zaptilo.ai/whatsapp-integration-zoho-invoice>
- Zaptilo: <https://zaptilo.ai>
- Email: connect@zaptilo.ai

## License

MIT — see [LICENSE](./LICENSE).
