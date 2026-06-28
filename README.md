# 🌉 CitizenBridge AI
### WhatsApp-First Government Scheme Navigator for India

[![UiPath AgentHack 2026](https://img.shields.io/badge/UiPath-AgentHack%202026-blue)](https://uipath-agenthack.devpost.com/)
[![Track](https://img.shields.io/badge/Track-1%20Maestro%20Case-orange)](https://uipath-agenthack.devpost.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Sonnet 4.6](https://img.shields.io/badge/AI-Claude%20Sonnet%204.6-purple)](https://anthropic.com)

> **55 crore Indian families are eligible for free ₹5 lakh health insurance under Ayushman Bharat. Only 16% are enrolled. CitizenBridge AI fixes this — entirely through WhatsApp.**

---

## 🎯 The Problem

India has 500+ government welfare schemes. Applying for them requires:
- A laptop or cyber café
- English literacy
- Navigating complex government portals
- Understanding bureaucratic processes

For **500 million rural Indians** — who have smartphones and WhatsApp but no digital literacy — these schemes are functionally inaccessible.

**The gap is not awareness. It's access.**

---

## 💡 The Solution

CitizenBridge AI is a **WhatsApp-first agentic platform** that brings India's government welfare schemes to every citizen's phone — in their own language, including voice notes for non-literate users.

Citizens simply **message a WhatsApp number in Hindi, Tamil, Telugu, Marathi, or any of 22 Indian languages**. AI agents handle everything:

- ✅ Eligibility checking (PM-JAY, NSP Scholarships, PM Matru Vandana)
- ✅ Document validation via Claude Vision (Aadhaar, PAN, Income Certificate)
- ✅ Aadhaar eKYC guidance
- ✅ Government portal filing (automated browser automation)
- ✅ Application tracking with proactive WhatsApp updates
- ✅ Exception handling and grievance filing
- ✅ Hospital empanelment finder post card approval

**The citizen never needs a laptop, a browser, or a middleman.**

---

## 🏗️ Architecture — 5 Layer Design

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 1: PERCEPTION                                     │
│  WhatsApp (text/photo/voice) → Twilio → UiPath webhook  │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: REASONING                                      │
│  6 Agents in UiPath Agent Builder + Claude Sonnet 4.6   │
│  Language Agent → Eligibility Agent → Document Agent    │
│  eKYC Agent → Exception Agent → Tracking Agent          │
├─────────────────────────────────────────────────────────┤
│  LAYER 3: ACTION                                         │
│  UiPath Studio browser automation → NHA Portal + NSP    │
│  Multi-channel: WhatsApp + Teams + Gmail + SMS          │
├─────────────────────────────────────────────────────────┤
│  LAYER 4: FEEDBACK                                       │
│  UiPath Action Centre → CSC Operator Dashboard (Apps)   │
│  Microsoft Teams Adaptive Cards → Supervisor alerts     │
├─────────────────────────────────────────────────────────┤
│  LAYER 5: MEMORY                                         │
│  UiPath Data Service → CitizenCase entities             │
│  UiPath Apps Impact Dashboard → Real-time analytics     │
└─────────────────────────────────────────────────────────┘
```

---

## 🔄 End-to-End Flow

```
Citizen WhatsApp (Hindi/Tamil/Telugu...)
         ↓
Twilio → UiPath Integration Service webhook
         ↓
Maestro Case opens → Language & Intent Agent
         ↓
Eligibility Agent (Claude) → PM-JAY / NSP match
         ↓
Document Intelligence Agent → Aadhaar photo validation
         ↓
eKYC Agent → OTP via WhatsApp
         ↓
Portal Filing Agent → NHA/NSP portal automation
         ↓
[HUMAN-IN-LOOP] CSC Operator reviews → Action Centre
         ↓
Approved → WhatsApp card number + nearest hospital
Rejected → Exception Agent diagnoses + fix guidance
         ↓
Maestro Case closed with full audit trail
```

---

## 🤖 6 AI Agents

| Agent | Role | Built With |
|-------|------|-----------|
| **Language & Intent Agent** | Detects language + scheme intent | Agent Builder + Claude |
| **Eligibility Agent** | Matches citizen to PM-JAY / NSP | Agent Builder + Claude |
| **Document Intelligence Agent** | Reads Aadhaar/PAN/Income cert photos | Agent Builder + Claude Vision |
| **eKYC Agent** | Guides OTP verification flow | Agent Builder + Claude |
| **Exception Agent** | Diagnoses rejections + fix guidance | Agent Builder + Claude |
| **Tracking Agent** | Monitors application status daily | Orchestrator + Claude |

---

## 🔌 Integrations (8 total)

| Integration | Purpose |
|-------------|---------|
| **Twilio WhatsApp** | Citizen inbound/outbound in 22 languages |
| **Twilio SMS** | Fallback if WhatsApp fails |
| **Claude API (Anthropic)** | Language detection, eligibility, Vision OCR, exception diagnosis |
| **Microsoft Teams** | Supervisor Adaptive Cards for escalations |
| **Gmail** | CSC operator notifications |
| **NHA Portal** | PM-JAY beneficiary registration (browser automation) |
| **NSP Portal** | National Scholarship Portal filing |
| **Google Maps API** | Nearest empanelled hospital finder |

---

## 🔧 UiPath Products Used (9)

1. **UiPath Maestro** — Case orchestration across all 8 journey steps
2. **UiPath Agent Builder** — All 6 AI agents built here
3. **UiPath Action Centre** — Human-in-loop CSC operator approval
4. **UiPath Integration Service** — Twilio, Teams, Gmail connectors
5. **UiPath Studio** — Browser automation for NHA/NSP portals
6. **UiPath Orchestrator** — Scheduled daily tracking agent
7. **UiPath Apps** — CSC Operator Dashboard + Impact Analytics
8. **UiPath Data Service** — CitizenCase, SchemeApplication entities
9. **UiPath IXP** — Document Understanding for Aadhaar/PAN

---

## 🎭 Demo Scenarios

### Scenario 1 — Happy Path (Senior Fast-Track)
> Ramesh, 72, UP sends Hindi WhatsApp → Agent detects 70+ senior → skips income check → eKYC guided → card approved → nearest hospital sent

### Scenario 2 — Exception: Aadhaar Mismatch
> Priya, 34, construction worker → application rejected → agent diagnoses exact field mismatch → sends Hindi fix guidance + nearest Aadhaar centre location

### Scenario 3 — Education Scheme
> Aisha, Class 10 student → sends Urdu message → agent switches to NSP scholarship → document validation → application filed → ₹600/month approved

---

## 📊 Impact Numbers

| Metric | Value |
|--------|-------|
| Eligible families | 55 crore |
| Current enrollment | 16% |
| Throughput vs manual | 62x (500 vs 8 applications/day) |
| Languages supported | 22 Indian languages |
| Schemes covered | PM-JAY, NSP Pre/Post Matric, PM Matru Vandana |
| Operational savings potential | ₹15,000 crore |

---

## 🚀 Setup Instructions

### Prerequisites
- UiPath Automation Cloud account (Labs sandbox)
- Twilio account (free sandbox)
- Anthropic API key (Claude Pro)
- GitHub account

### Step 1 — Clone the repo
```bash
git clone https://github.com/bhushankit/citizenbridge-ai.git
cd citizenbridge-ai
```

### Step 2 — Deploy mock portals
Upload `mock-portals/nha_mock_portal.html` to Netlify or GitHub Pages.

### Step 3 — Configure Twilio WhatsApp Sandbox
1. Sign up at twilio.com
2. Go to Messaging → Try WhatsApp
3. Note your Account SID, Auth Token, Sandbox number
4. Set webhook URL to your UiPath Integration Service endpoint

### Step 4 — Import UiPath solution
1. Open UiPath Studio
2. Import solution from `/uipath-solution` folder
3. Configure connections in Integration Service
4. Deploy to Automation Cloud

### Step 5 — Configure environment variables
```
ANTHROPIC_API_KEY=your_claude_api_key
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
```

### Step 6 — Test with demo profiles
Use the test citizen profiles in `/test-data/` folder:
- `ramesh_senior.json` — Happy path
- `priya_mismatch.json` — Exception scenario
- `aisha_scholarship.json` — Education path

---

## 📁 Repository Structure

```
citizenbridge-ai/
├── README.md
├── LICENSE
├── mock-portals/
│   ├── nha_mock_portal.html      # PM-JAY registration mock
│   ├── nsp_mock_portal.html      # Scholarship portal mock
│   └── grievance_form.html       # Grievance filing mock
├── eligibility-data/
│   ├── pmjay_eligibility.json    # PM-JAY scheme rules
│   └── nsp_eligibility.json      # NSP scholarship rules
├── test-data/
│   ├── ramesh_senior.json        # Test profile 1
│   ├── priya_mismatch.json       # Test profile 2
│   └── aisha_scholarship.json    # Test profile 3
├── agent-prompts/
│   ├── eligibility_agent.md      # System prompt
│   ├── document_agent.md         # System prompt
│   └── exception_agent.md        # System prompt
├── uipath-solution/
│   └── [UiPath exported solution files]
└── docs/
    └── architecture-diagram.png
```

---

## 👥 Team

**Team VidyArogya AI** — UiPath AgentHack 2026

Built with ❤️ for India's 500 million citizens who deserve access to the welfare they're entitled to.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) file for details.

---

*Built for UiPath AgentHack 2026 — Track 1: Maestro Case*
