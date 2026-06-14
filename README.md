# ProEdge Advisory AI Virtual Office

**Intelligent Client Enquiry and Support Ticket Automation System**

Submitted to the 10Alytics Business Hack-AI-Thon 2026 — AI Automation Track, Case Study A
**Hack ID:** HACK-0009 | **Hashtag:** #10ABHackAIThon

Built by **Glory Akosa-Obidike, Esq.** — Principal Consultant, ProEdge Advisory | Certified AI Automation Engineer

---

## Live Links

- **Live App:** https://proedge-ai-office.lovable.app
- **Demo Video:** https://www.loom.com/share/a273c52f80a94490883273028331a5bb
- **Google Sheets Tracker:** https://docs.google.com/spreadsheets/d/1wFQyZ0VDHvfy1UM_M5-l6T4nNBr6xMdclgGBQ1Pf-Qs

---

## The Problem

ProEdge Advisory is a Lagos-based corporate and commercial legal, HR, compliance, and business advisory firm. Before this project, every client enquiry was handled manually — reading each message, deciding which department should handle it, drafting responses, generating Bills of Charges, and updating records by hand. This consumed 2-4 hours daily and resulted in missed enquiries, delayed responses, billing errors, and zero management visibility into enquiry volumes or resolution rates.

## The Solution

A fully automated, AI-powered client enquiry and support ticket system built with **n8n**, **Claude AI (Anthropic)**, **Gmail**, **Telegram**, **Termii SMS**, **Google Sheets**, **Paystack**, and a live frontend on **Lovable**. The system covers the entire client journey — from first enquiry through classification, acknowledgement, billing, notification, payment confirmation, matter completion, and weekly reporting — with zero manual intervention required.

It is **live and operational today**, not a prototype.

---

## The Five Workflow Chains (29 nodes total)

### 1. Client Intake
When a client submits a matter on the Virtual Office, a webhook fires into n8n. Claude AI reads the matter, classifies it into one of seven departments, assigns a priority (HIGH / MEDIUM / LOW), calculates the correct professional fee, drafts a client response, and writes an internal action note. Three branded emails fire automatically — client acknowledgement, Bill of Charges, and an internal alert to Glory. Telegram fires instantly with the full ticket summary, and Termii sends an SMS for HIGH priority matters. Every ticket is logged to Google Sheets.

### 2. Welcome Email
When a new client signs up on the Virtual Office, they automatically receive a branded welcome email introducing all seven departments.

### 3. Payment Confirmation
A Paystack webhook receives payment confirmations automatically, sending Glory a payment alert and the client a professional receipt.

### 4. Matter Completion
When a matter is marked complete, the client receives a delivery notification email followed by an automated feedback request.

### 5. Weekly Intelligence Report
Every Monday at 8AM, a scheduled workflow reads all tickets from Google Sheets and sends Glory a full HTML report covering total tickets, open matters, department breakdown, and recent activity.

---

## AI Integration — Claude AI (claude-sonnet-4-6)

Claude AI is called via an HTTP Request node to the Anthropic API and is the core intelligence engine of the system. It is given a structured prompt and returns JSON containing:

- `confirmedDepartment` — routes the matter to 1 of 7 departments
- `priority` — HIGH / MEDIUM / LOW
- `priorityReason` — why that priority was assigned
- `matterSummary` — a 2-3 sentence professional summary
- `category` — matter category for fee calculation
- `urgencyIndicators` — deadlines, regulatory dates, etc.
- `draftResponse` — a professional client-ready response
- `internalNote` — an action note for Glory

**Fee calculation logic (AI-triggered):**
- Compliance & Corporate Affairs: NGN 70,000 base + NGN 40,000 per additional million shares
- Property & Real Estate: 10% of transaction value
- All other services: proforma invoice within 24 hours

A human review step is built in — Glory reviews every AI-drafted response before it is sent to the client.

---

## Tools Used

| Tool | Purpose |
|---|---|
| n8n | Automation engine — 29 nodes, 5 workflow chains |
| Claude AI (Anthropic) | Classification, prioritisation, fee calculation, response drafting |
| Lovable | Live client-facing Virtual Office frontend |
| Gmail (OAuth2) | All automated email delivery |
| Telegram Bot API | Real-time ticket notifications |
| Termii | SMS alerts for HIGH priority matters |
| Google Sheets | Central CRM / ticket tracker |
| Paystack | Payment webhook and confirmation |
| ngrok | Exposes local n8n instance for webhook reception |

---

## Real World Impact

- Client response time reduced from 24-48 hours to under 60 seconds
- Zero enquiries missed — every matter automatically captured and logged
- Bills of Charges generated instantly with accurate fee calculations
- Complete client journey automated from first contact to feedback collection
- Weekly automated business intelligence with zero manual effort

---

**ProEdge Advisory** | Excellence. Integrity. Results.
1 Marigold Avenue, By Ixora Court, Coop Villa, Badore, Ajah, Lekki Peninsula, Lagos State
Tel: +234 8062930724 | Admin.proedge@gmail.com

