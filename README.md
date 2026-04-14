# n8n Error Handler + Retry Pattern

**Free template from the n8n Templates Pack**

A production-ready error handling pattern for n8n with exponential backoff retry. This pattern doesn't exist in Zapier.

## What It Does

- Automatic retry with exponential backoff (2s, 4s, 8s)
- Configurable max attempts
- Clean success vs failure paths
- Final failure alerting hook

## Quick Start

1. Download `05-error-handler-retry.json`
2. Open n8n → Workflows → Import from File
3. Click Execute Workflow
4. Watch the retry behavior (randomly fails to demo the pattern)

## How It Works

```
[Trigger] → [Main Operation] ─success→ [Success] → [End]
                │
                └error→ [Handle Error] → [Retry?] ─yes→ [Wait] → [Retry]
                                            │
                                            └no→ [Final Failure] → [End]
```

The key is `onError: "continueErrorOutput"` — errors route to a second output instead of stopping the workflow.

## Customization

**Change max attempts:**
```javascript
const maxAttempts = 5; // Default is 3
```

**Change backoff:**
```javascript
// Linear (5, 10, 15 seconds)
backoffSeconds: attemptNumber * 5

// Fixed delay
backoffSeconds: 10
```

## Requirements

- n8n 1.30+
- No external credentials needed

---

## Want More?

The **full n8n Templates Pack** includes:

- 5 production-ready workflow templates
- Complete Zapier → n8n Migration Guide
- Credentials setup guide (Gmail, Notion, Slack, Stripe OAuth)

**Templates included:**
1. RSS to Email Digest
2. Webhook Router with branching
3. Notion Database to Weekly Report
4. Stripe Payment → Slack + Email
5. Error Handler + Retry (this one)

**Get the full pack:** [n8n Templates Pack on Gumroad](https://kenilshah8.gumroad.com/l/nxbmbj)

---

*Built for Zapier refugees who want real error handling.*
