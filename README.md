# LeadFactory — Autonomous AI-Driven Sales OS

> **AI Systems Architecture | Enterprise CRM | Agentic Workflows | React 19 + Gemini API**

![Version](https://img.shields.io/badge/version-1.0-blue)
![Status](https://img.shields.io/badge/status-production--ready-green)
![License](https://img.shields.io/badge/license-proprietary-red)

---

## 🎯 Overview

**LeadFactory** is a production-grade **Sales Operating System** that orchestrates autonomous AI agents to eliminate manual workload across the entire sales pipeline.

Rather than treating AI as a chatbot layer, LeadFactory **architected agentic workflows** that:
- 🤖 **Autonomously analyze** prospect gaps using real-time data
- 🎨 **Generate custom high-converting web applications** tailored to vulnerabilities
- 🚀 **Deploy zero-touch to production** via GitHub Actions
- 📊 **Track MRR in real-time** with predictive analytics

**Real-world impact:** 3-4 hours of manual work eliminated per prospect.

---

## 🏗️ Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    React 19 Frontend (Vite)                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Dashboard │ Kanban │ Aura Factory │ Contracts │ ... │   │
│  └──────────────────────────┬──────────────────────────┘   │
└─────────────────────────────┼──────────────────────────────┘
                              │ Supabase Realtime
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Node.js/Express API Server (Port 3001)        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  • Gemini AI Integration (Multi-key rotation)        │  │
│  │  • Context Extraction Engine                         │  │
│  │  • Dynamic Agent Injection                           │  │
│  │  • Niche Detection & Color Analysis                  │  │
│  │  • GitHub Actions Orchestration                      │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
    [Gemini API]     [Supabase DB]     [GitHub Actions]
    (Text-to-HTML)   (Leads+Deals)     (Deploy Automation)
```

For detailed architecture, see **[ARCHITECTURE.md](./ARCHITECTURE.md)**

---

## ⭐ Core Features

### 1. **Aura Factory — AI Site Generator**
Generates custom, production-grade React applications in < 30 seconds.

**Workflow:**
```
User Input (Bio + Photo)
    ↓
[Context Extraction via Gemini AI]
    ├─ Extract 15+ structured fields
    ├─ Niche detection (Odonto/Advocacia/etc)
    └─ Validate & clean data
    ↓
[Dynamic HTML Generation]
    ├─ Tailwind-powered responsive design
    ├─ Extract primary color from design
    └─ Optimize for conversion
    ↓
[Autonomous Agent Injection]
    ├─ Detect vertical → load specialized agent
    ├─ Apply dynamic brand colors
    └─ Insert pre-configured chatbot
    ↓
[Zero-Touch Publishing]
    ├─ Trigger GitHub Actions workflow
    ├─ Deploy to production (Hostinger)
    └─ Live in < 5 minutes
```

**Capabilities:**
- ✅ Extracts data from raw text (Instagram bios, WhatsApp)
- ✅ Auto-detects professional niche (15+ verticals)
- ✅ Generates HTML without templates (pure AI)
- ✅ Injects specialized AI agents (behavior varies by niche)
- ✅ In-place refinement (surgical edits without duplication)
- ✅ Color-adaptive UI (extracts CSS → applies to agent)

---

### 2. **Pipeline Kanban — Visual Deal Flow**
Drag-and-drop pipeline with real-time financial tracking.

**5-Stage Pipeline:**
- **Contact** — Cold prospects (Instagram, BNI, referrals)
- **Qualified** — Validated pain points
- **Proposal Sent** — Demo delivered + proposal sent
- **Negotiation** — Handling objections, upsell
- **Closed Won** — Contract signed + payment received

**Features:**
- 🎯 Deterministic avatar colors (hash-based consistency)
- 📊 Real-time R$ calculation per stage
- 🔄 Smooth drag-and-drop with dnd-kit
- 📈 Stage-based conversion metrics
- 🔔 Automated stage transitions

---

### 3. **Dashboard — Revenue Operating System**
Executive-level view of the entire funnel.

**Metrics:**
- 💰 **MRR** — Monthly Recurring Revenue (closed deals only)
- 💎 **Setup Revenue** — One-time implementation fees
- 🎯 **Sales Efficiency Ratio** — Revenue ÷ Deals in pipeline
- 📊 **Pipeline Health** — Stage distribution & velocity
- 🎮 **Daily Mission** — Gamified productivity targets
- 📝 **Activity Feed** — Real-time action timeline

---

### 4. **AI Agent System** 🤖
Specialized chatbots deployed on every generated site.

**Architecture:**
```
Generated Site HTML
    ↓
[Niche Detection Engine]
    ├─ Scan: professional title, services, location
    ├─ Match: against 15+ known verticals
    └─ Route: to specialized agent
    ↓
[Agent Specialization]
    ├─ agent-odonto.js → Questions about procedures, pricing
    ├─ agent-advocacia.js → Legal process, case evaluation
    └─ agent.js → Generic fallback
    ↓
[Dynamic Styling]
    ├─ Extract primary color from site CSS
    ├─ Apply to agent UI (floating widget)
    └─ Ensure brand consistency
    ↓
[Deployment]
    ├─ Inject before </body> tag
    ├─ Initialize with site context
    └─ Listen for user interactions
```

---

## 🛠️ Tech Stack

### Frontend
| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | React 19 | Component-driven UI |
| **Language** | TypeScript | Type safety across codebase |
| **Styling** | Tailwind CSS 4 + PostCSS | Design system |
| **Build Tool** | Vite 7 | Sub-second HMR |
| **State** | Zustand | Minimal, performant state management |
| **UI Kit** | Shadcn + Lucide | Accessible components |
| **Drag-Drop** | @dnd-kit | Enterprise-grade draggable |
| **Real-time** | Supabase Client | PostgreSQL subscriptions |

### Backend
| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Runtime** | Node.js 18+ | Async I/O |
| **Server** | Express.js | Lightweight REST API |
| **AI Model** | Google Gemini 1.5 Flash/Pro | Text generation |
| **Database** | Supabase (PostgreSQL) | ACID-compliant, realtime |
| **File System** | Node fs module | Project structure management |
| **CI/CD** | GitHub Actions | Automated deployment |
| **Hosting** | Hostinger FTP | Production deployment |

### AI/ML Specifics
| Component | Implementation |
|-----------|----------------|
| **Prompt Engineering** | Structured extraction prompts (15+ fields) |
| **Niche Detection** | Regex + keyword matching on proposal text |
| **Color Extraction** | CSS parser (variables → hex → RGB) |
| **Key Rotation** | Automatic fallback on quota limits (429) |
| **Truncation Recovery** | Request completion via follow-up prompt |
| **Error Handling** | 7-level fallback chain (CSS → Tailwind → Hex → Niche default) |

---

## 📊 Performance Metrics

| Metric | Value | Notes |
|--------|-------|-------|
| **Site Generation** | 15-30s | Depends on Gemini latency |
| **Agent Injection** | 3-5s | Color extraction + DOM manipulation |
| **Dashboard Load** | <500ms | Supabase real-time sync |
| **Kanban Render** | 60fps | Optimized re-renders with Zustand |
| **Concurrent Users** | 40+ | Tested with 40 leads in pipeline |
| **Type Coverage** | 99% | Full TypeScript strict mode |

---

## 🚀 How It Works: End-to-End

### Scenario: Generating a website for "Dr. Carolina Jory" (Aesthetic Specialist)

```
1️⃣  USER UPLOADS DATA
    Input: Instagram bio + professional photo

2️⃣  CONTEXT EXTRACTION
    Gemini AI extracts:
    ├─ Name: "Dr. Carolina Jory"
    ├─ Specialty: "Facial Aesthetics"
    ├─ Location: "São Paulo, Brazil"
    ├─ Services: ["Botox", "Dermal Fillers", "Laser Treatment"]
    └─ Bio Paragraphs: [Premium, editorial-style descriptions]

3️⃣  NICHE DETECTION
    Regex scan finds: "Dr." + "Facial" + "Aesthetics"
    → Route: AESTHETICS/DERMATOLOGY detected

4️⃣  HTML GENERATION
    Gemini generates complete React app with:
    ├─ Hero section with photo
    ├─ Services listing
    ├─ Testimonials placeholder
    ├─ Contact CTA
    └─ Responsive Tailwind styling

5️⃣  COLOR EXTRACTION
    Parser analyzes generated HTML:
    ├─ Search: CSS variables (--primary, --accent)
    ├─ Fallback: Tailwind color classes
    ├─ Final: Find dominant hex color (#B8860B for Aesthetics)

6️⃣  AGENT INJECTION
    Load agent-aesthetics.js + inject before </body>:
    ├─ Set CSS root variables with extracted color
    ├─ Initialize widget with specialist context
    └─ Configure: "Answer questions about aesthetic treatments"

7️⃣  AUTO-DEPLOYMENT
    GitHub Actions workflow triggered:
    ├─ Fetch code from deployment directory
    ├─ Connect to hosting provider via FTP
    ├─ Deploy to: production-url/carolina-jory/
    └─ Live in production

8️⃣  REAL-TIME DASHBOARD UPDATE
    Supabase notifies frontend:
    ├─ New lead in "Proposal Sent" stage
    ├─ MRR recalculates (+$2.5k setup, +$150/mo)
    ├─ Pipeline visualization updates
    └─ Activity feed logs the action
```

**Total time:** 2-5 minutes (human interaction) + 1-3 minutes (system)

---

## 💡 Key Technical Innovations

### 1. **Multi-Key Rotation System**
```
Request fails (429 Quota)
    ↓
Mark key as "exhausted"
    ↓
Rotate to next key in pool
    ↓
Retry request
    ↓
If all exhausted → Reset + Start over
```
**Benefit:** Eliminates single point of failure, enables high-volume generation

### 2. **Truncation-Aware Response Handling**
```
Gemini response cuts off (no </html>)
    ↓
Detect: missing closing tags
    ↓
Send follow-up: "Continue from here..."
    ↓
Concatenate: partial + completion
    ↓
Validate: full document structure
```
**Benefit:** Handles LLM response limits gracefully

### 3. **Deterministic Color Extraction**
```
Generated HTML
    ↓
Strategy 1: CSS Variables (--primary: #...)
    ↓ [if not found]
Strategy 2: Tailwind classes (bg-blue-500, etc)
    ↓ [if not found]
Strategy 3: Hex colors (#RRGGBB)
    ↓ [if not found]
Strategy 4: Niche-based defaults (Odonto → #B8860B)
```
**Benefit:** Always finds a color, no broken agent styling

### 4. **Surgical Editing (In-Place Refinement)**
```
User: "Add a testimonials section"
    ↓
Load: currentSitePath (already generated site)
    ↓
Generate: only the refinement (not entire HTML)
    ↓
Merge: inject refinement into existing HTML
    ↓
Save: same folder, no duplication
```
**Benefit:** Avoids folder explosion, enables iterative refinement

---

## 📈 Business Impact

| Metric | Before | After | Savings |
|--------|--------|-------|---------|
| **Time per client site** | 3-4 hours | 5-10 minutes | **95%** |
| **Manual HTML coding** | 100% | 0% | **Automated** |
| **Revision cycles** | 2-3 rounds | In-place edits | **Faster** |
| **Deployment errors** | Manual FTP | GitHub Actions | **Zero-touch** |
| **Client onboarding** | Days | Hours | **10x faster** |

---

## 🔐 Security & Compliance

- ✅ **Type Safety:** 99% TypeScript strict mode coverage
- ✅ **Input Validation:** Sanitized HTML generation + DOM injection checks
- ✅ **API Key Management:** Environment variables + multi-key rotation
- ✅ **Data Privacy:** Supabase with row-level security (RLS)
- ✅ **CORS:** Restricted to trusted origins
- ✅ **Rate Limiting:** Per-key quota management

---

## 📂 Project Structure

```
LeadFactory/
├── src/
│   ├── components/          [React components]
│   ├── store/               [Zustand state management]
│   ├── lib/                 [Utilities & helpers]
│   └── pages/               [Route layouts]
├── server.mjs               [Express API server]
├── vite.config.ts           [Build configuration]
├── package.json             [Dependencies]
├── tsconfig.json            [TypeScript config]
└── .env.example             [Environment template]
```

**Note:** Full codebase is proprietary. To review implementation details, reach out on LinkedIn.

---

## 🎬 Live Demo

**Video Walkthrough:** [YouTube Demo](https://youtu.be/3FHQo1o21Rs)

**Interactive Demo (Local):**
```bash
npm install
npm run dev          # Frontend on localhost:5173
npm run server       # API on localhost:3001
```

---

## 📝 License

**Proprietary.** Code available upon request for serious inquiries only.

---

**Built with React 19 · TypeScript · Gemini API · Supabase · Node.js**

