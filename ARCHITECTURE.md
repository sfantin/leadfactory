# LeadFactory — Detailed System Architecture

## 📐 High-Level System Design

```
┌────────────────────────────────────────────────────────────────┐
│                          End User                              │
│                    (Sales Manager / CEO)                       │
└────────────────────────────┬─────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  React 19 App   │ (Vite)
                    │  - Dashboard    │ Port 5173
                    │  - Kanban       │
                    │  - AI Factory   │
                    └────────┬────────┘
                             │ HTTP/WebSocket
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
   [Supabase]         [Express API]       [External APIs]
   PostgreSQL         Port 3001           - Gemini AI
   Real-time          (Node.js)           - GitHub API
   ┌─────────┐        ┌────────┐          - Hostinger FTP
   │Leads    │        │Context │
   │Deals    │◄───────┤Extract │
   │Pipeline │        │Handler │
   │Activity │        └────────┘
   └─────────┘

```

---

## 🎨 Frontend Architecture (React 19 + TypeScript)

### Component Hierarchy

```
App (Router/Auth)
├── Sidebar
│   ├── Navigation
│   ├── Language Toggle (i18n)
│   └── Settings
│
└── Main Content
    ├── Dashboard
    │   ├── MRR Widget (real-time from Supabase)
    │   ├── Setup Revenue
    │   ├── Sales Metrics
    │   └── Activity Feed
    │
    ├── KanbanBoard
    │   ├── 5 Column Stages
    │   │   ├── DraggableCard (dnd-kit)
    │   │   ├── Avatar Component
    │   │   └── Value Display
    │   └── Column Header
    │       ├── Stage name
    │       ├── Deal count
    │       └── Total R$
    │
    ├── AuraFactory ⭐ (AI Site Generator)
    │   ├── TemplateSelector
    │   ├── DataExtractor (calls /api/extract-client-data)
    │   ├── SiteGenerator (calls /api/generate)
    │   ├── PreviewFrame (iframe sandbox)
    │   ├── SurgicalEditor (in-place refinement)
    │   └── DebugConsole
    │
    ├── ContractFactory
    │   ├── TemplateSelector
    │   └── ProposalGenerator
    │
    ├── Playbook
    │   ├── SalesScripts
    │   └── ProcessGuidelines
    │
    ├── LeadList
    │   ├── LeadTable
    │   └── LeadDetailModal
    │
    └── SEOCockpit
        ├── SiteAudit
        └── MetaEditor
```

### State Management (Zustand)

```
Store Structure:
┌──────────────────────────────────────┐
│         useStore (Zustand)           │
├──────────────────────────────────────┤
│ State:                               │
│  - leads: Lead[]                     │
│  - activeTab: string                 │
│  - currentUser: User                 │
│  - darkMode: boolean                 │
│  - language: 'pt' | 'en'             │
│                                      │
│ Actions:                             │
│  - fetchLeads()                      │
│  - addLead()                         │
│  - updateLead()                      │
│  - moveLead(stage)                   │
│  - generateSite()                    │
│  - publishSite()                     │
│                                      │
│ Persistence:                         │
│  └─ localStorage (auto-sync)         │
└──────────────────────────────────────┘
```

### Data Flow: Drag-and-Drop Lead

```
User drags Lead Card from "Contato" → "Qualificado"
                    │
                    ▼
        onDragEnd(event) triggered
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
   Extract IDs          Update Zustand
   (lead_id,            store.updateLead({
    stage_id)               id: lead_id,
        │                   stage: "QUALIFICADO"
        │               })
        │                   │
        ▼                   ▼
   Supabase             Local state
   .update()            updates
        │                   │
        ▼                   ▼
   DB persists          UI re-renders
                        │
                        ▼
                   Dashboard MRR
                   recalculates
                   │
                   ▼
              Activity Feed
              logs action
```

---

## 🤖 Backend Architecture (Node.js/Express)

### API Endpoints

#### 1. **Site Generation Pipeline**

```
POST /api/extract-client-data
├─ Input: { text: string, keyIndex: number }
├─ Process:
│  ├─ Send to Gemini with extraction prompt
│  ├─ Parse JSON response
│  ├─ Validate fields (name, clinic, services, etc)
│  └─ Clean corrupted data (newlines, length)
└─ Output: { NOME, CLINICA, ESPECIALIDADE, ... }

POST /api/generate
├─ Input: {
│    model: "gemini-1.5-flash",
│    prompt: string,
│    keyIndex: number,
│    imageData: base64,
│    profName: string,
│    includeAgent: boolean,
│    templateSourcePath: string
│  }
├─ Process:
│  ├─ [Retry Loop] Attempt with key[i]
│  │  ├─ Call Gemini API
│  │  ├─ Handle 429 (quota) → rotate key
│  │  ├─ Handle 400 (invalid) → mark key, rotate
│  │  └─ Success → mark key as "working"
│  │
│  ├─ Clean HTML (extract from markdown)
│  ├─ Validate tags (doctype, html, body)
│  ├─ Auto-complete if truncated
│  │
│  ├─ Create folder structure:
│  │  └─ D:/GOOGLE_DRIVE/Clients/[ClientName_Timestamp]/
│  │     ├─ 00_BRAIN/wpp.txt
│  │     ├─ 01_PUBLIC_SITE/index.html
│  │     ├─ 02_LEGAL/
│  │     └─ 03_RAW_ASSETS/
│  │
│  ├─ Save image (if provided)
│  ├─ Copy template assets
│  ├─ Normalize image references (foto.jpg)
│  │
│  ├─ [Agent Injection] if includeAgent:
│  │  ├─ Detect niche (odonto/advocacia/default)
│  │  ├─ Load specialized agent JS
│  │  ├─ Extract primary color
│  │  ├─ Inject <style> + <script> before </body>
│  │  └─ Log injection steps
│  │
│  └─ Save final HTML
└─ Output: {
     success: true,
     html: string,
     savedPath: string,
     agentLogs: Log[]
   }

POST /api/publish
├─ Input: { clientFolder, clientName }
├─ Process:
│  ├─ Create PROJETOS_AURA/[ClientName]/deploy/
│  ├─ Copy generated site files
│  ├─ Generate .htaccess (RewriteRules)
│  ├─ Create GitHub Actions workflow YAML
│  ├─ Git add + commit
│  ├─ Git push origin main
│  │  └─ Triggers GitHub Actions
│  │      └─ Deploys to Hostinger via FTP
│  └─ Return publishUrl
└─ Output: {
     publishUrl: string,
     nomeFormatado: string
   }

GET /api/keys
├─ Return: { count: number, status: KeyStatus[] }
└─ Shows: key#, lastUsed, errorCount

GET /api/templates
├─ Recursively scan legacy/TEMPLATES/
└─ Return: [{ path, name, niche }, ...]

GET /api/template-file/:templateName
└─ Serve specific template HTML
```

### AI Integration: Multi-Key Rotation

```
┌─────────────────────────────────────────────┐
│     Gemini API Key Pool (3-5 keys)          │
├─────────────────────────────────────────────┤
│ Key#0: AIzaSy... [status: working]          │
│ Key#1: AIzaSy... [status: untested]         │
│ Key#2: AIzaSy... [status: exhausted]        │
│ Key#3: AIzaSy... [status: invalid]          │
└─────────────────────────────────────────────┘
        │
        ▼
Start request with Key#0
        │
    ┌───┴───────────────┬──────────────────────┐
    │                   │                      │
  200               429               400 or other
   ✅             (Quota)           (Invalid/Error)
   │               │                  │
Mark           Mark           Mark key invalid
"working"     "exhausted"     Rotate to next
│               │                  │
└───────────────┴──────────────────┘
   │
   ▼
Return response OR retry with next key
```

### Context Extraction Prompt

```javascript
const extractionPrompt = `
Você é um extrator de dados especializado.
Analise o texto abaixo (bio profissional) e extraia:

CAMPOS:
- NOME: pessoa física (Dra. Nome Sobrenome)
- CLINICA: nome da empresa/clínica
- ESPECIALIDADE: serviço principal
- WHATSAPP: somente dígitos
- EMAIL, ENDERECO, BAIRRO, CIDADE_UF
- INSTAGRAM: handle
- DIFERENCIAIS: array de certificações
- SERVICOS: array de procedimentos
- BIO_PARAGRAFO1: texto premium (editorial)
- BIO_PARAGRAFO2: filosofia/abordagem
- HEADLINE_POETICA: "A Arte do Rejuvenescimento"
- SUBHEADLINE: frase apoio elegante

🔴 REGRA CRÍTICA NOME:
Extrair PESSOA FÍSICA, nunca clínica/empresa.
Procure padrão "Dra Nome CRBM 4909" ou similar.

Retorne APENAS JSON válido (sem markdown).
`;
```

### Niche Detection Logic

```
input: profName + htmlContent (first 2000 chars)
                    │
        ┌───────────┴────────────┐
        │                        │
        ▼                        ▼
   Test Odonto           Test Advocacia
   Keywords              Keywords
   │                     │
   └─ /odonto|dent|      └─ /advoca|
     clínica|             jurídic|direito|
     harmoniza|           juiz|proces|
     estética|            oab|escritório/i
     botox|
     implante/i
   │                     │
   ▼                     ▼
True?                  True?
│                      │
├─YES─► Load         ├─YES─► Load
│     agent-odonto  │     agent-advocacia
│                   │
├─NO──┴─────────────┴─ NO ──► Load agent.js
│                              (Generic)
└─────────────────────────────────────────
              │
              ▼
         Set agentType
         + detectedNiche
```

### Color Extraction Strategy

```
Receive: cleanedHtml (complete site)
                    │
        ┌───────────┴────────────────────┐
        │                                │
    Strategy 1              Strategy 2-4 Fallback
    CSS Variables           Tailwind + Hex
        │                      │
        ▼                      ▼
  --primary: #HEX?      bg-blue-500?
  --accent: #HEX?       bg-red-400?
  --brand: #HEX?                │
        │                       ▼
        │                  Hex #RRGGBB?
        │                      │
        ▼                      ▼
    Found?                 Found?
    │                      │
    ├─YES─► Return    ├─YES─► Return
    │                  │
    └─NO──┐           └─NO──┐
          │                 │
          └────┬────────────┘
               │
               ▼
          Fallback by Niche
          ├─ odonto → #B8860B (gold)
          ├─ advocacia → #1e3a8a (navy)
          └─ default → #3b82f6 (blue)
               │
               ▼
          Return RGB (for CSS)
```

---

## 🗄️ Database Schema (Supabase/PostgreSQL)

```sql
-- Leads Table
CREATE TABLE leads (
  id UUID PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  empresa VARCHAR(120),
  especialidade VARCHAR(100),
  email VARCHAR(100),
  whatsapp VARCHAR(20),
  instagram VARCHAR(50),
  stage VARCHAR(30) DEFAULT 'CONTATO',
  valor_mensal DECIMAL(10, 2),
  valor_setup DECIMAL(10, 2),
  data_criacao TIMESTAMP DEFAULT NOW(),
  data_atualizacao TIMESTAMP DEFAULT NOW(),
  profissional_id UUID REFERENCES users(id)
);

-- Activity Log
CREATE TABLE activity_log (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  acao VARCHAR(100),
  descricao TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Users (CRM access)
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(100) UNIQUE NOT NULL,
  role VARCHAR(20) DEFAULT 'sales', -- admin, sales, manager
  created_at TIMESTAMP DEFAULT NOW()
);

-- Contracts/Proposals
CREATE TABLE propostas (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  template_id UUID,
  conteudo TEXT,
  data_envio TIMESTAMP,
  status VARCHAR(20) -- enviado, aceito, rejeitado
);
```

---

## 🚀 Deployment Pipeline (CI/CD)

### GitHub Actions Workflow (Auto-Generated)

```yaml
name: Deploy [ClientName]

on:
  push:
    branches:
      - main
    paths:
      - 'PROJETOS_AURA/[ClientName]/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: 📂 Sync with Hostinger
        uses: SamKirkland/FTP-Deploy-Action@v4.3.5
        with:
          server: ${{ secrets.FTP_SERVER }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          local-dir: ./PROJETOS_AURA/[ClientName]/deploy/
          server-dir: ./.

      - name: ✅ Deployment Complete
        run: echo "🎉 Site live at https://setedeouros.com.br/showroom/[slug]/"
```

### Deployment Flow

```
Code Push to GitHub
        │
        ▼
GitHub detects change in:
  PROJETOS_AURA/Carolina_Jory/
        │
        ▼
Trigger workflow:
  deploy-carolina-jory.yml
        │
        ▼
FTP credentials from GitHub Secrets
        │
        ▼
Connect to Hostinger
        │
        ▼
Sync files:
  /deploy/* → /public_html/showroom/carolina-jory/
        │
        ▼
Apache reads .htaccess
        │
        ▼
RewriteRules enable SPA routing
        │
        ▼
Live at: setedeouros.com.br/showroom/carolina-jory/
        │
        ▼
Agent chatbot initializes
User can interact
```

---

## 📊 Data Flow: End-to-End Example

### Scenario: Generate site for "Dra. Carolina Jory"

```
1. USER INTERFACE
   User clicks "Aura Factory" → Fills form:
   {
     profName: "Dra. Carolina Jory",
     bio: "Especialista em harmonização...",
     photo: <base64>,
     template: "odonto",
     includeAgent: true
   }

2. FRONTEND ACTION (React)
   - Zustand action: generateSite()
   - POST /api/generate with form data
   - Show loading spinner

3. BACKEND PROCESSING (Node.js)
   A. Key Rotation:
      ├─ Try Key#0 (gemini-1.5-flash)
      ├─ Get 429 (quota limit)
      └─ Rotate to Key#1

   B. AI Generation:
      ├─ Call Gemini with site generation prompt
      ├─ Receive HTML + CSS
      └─ Validate structure

   C. Niche Detection:
      ├─ Scan: "Dra" + "Carolina Jory" + "harmonização"
      ├─ Match: ODONTOLOGIA/ESTÉTICA
      └─ Set agentType = "agent-odonto"

   D. Color Extraction:
      ├─ Parse HTML for --primary color
      ├─ Find: Tailwind classes (bg-amber-700)
      ├─ Convert: #d97706 (amber)
      └─ To RGB: 217, 119, 6

   E. Agent Injection:
      ├─ Load agent-odonto.js (500 lines)
      ├─ Wrap in <script> with color variables
      ├─ Insert before </body> tag
      └─ Log all steps

   F. File System:
      ├─ Create: D:/GOOGLE_DRIVE/Clients/
      │           Carolina_Jory_20260322145905/
      │
      ├─ Save structure:
      │  ├─ 00_BRAIN/wpp.txt
      │  ├─ 01_PUBLIC_SITE/
      │  │  ├─ index.html (agent injected)
      │  │  ├─ foto.jpg (from upload)
      │  │  └─ assets/ (template CSS/images)
      │  ├─ 02_LEGAL/
      │  └─ 03_RAW_ASSETS/
      │
      └─ Save image + HTML

4. FRONTEND UPDATE (Real-time)
   ├─ Receive response with savedPath
   ├─ Show site preview in iframe
   ├─ Display agent logs in debug console
   └─ Enable "Refine" editor

5. PUBLISH (Optional)
   ├─ Click "🚀 Publish to Production"
   ├─ POST /api/publish
   │
   ├─ Backend:
   │  ├─ Copy to: PROJETOS_AURA/Carolina_Jory/deploy/
   │  ├─ Create .htaccess
   │  ├─ Create deploy-carolina-jory.yml
   │  ├─ git add + commit + push
   │  └─ Trigger GitHub Actions
   │
   └─ GitHub Actions:
      ├─ FTP connect to Hostinger
      ├─ Sync to: /showroom/carolina-jory/
      └─ Live in <5 min

6. SUPABASE REALTIME UPDATE
   ├─ Dashboard detects new lead
   ├─ Adds to "Proposta Enviada" stage
   ├─ Activity log records event
   ├─ MRR recalculates (+R$2,500 setup)
   └─ Frontend re-renders (via Zustand + Supabase sub)

7. USER SEES
   ✅ Site live: setedeouros.com.br/showroom/carolina-jory/
   ✅ Chatbot active: color-matched agent ready
   ✅ Dashboard updated: new deal in pipeline
   ✅ Activity log: timestamped action recorded
```

---

## 🔒 Error Handling & Fallbacks

### Multi-Layer Error Recovery

```
Level 1: Prompt Validation
└─ Text too short? → Reject before API call

Level 2: API Call Retry
├─ Timeout? → Retry with exponential backoff
├─ 429 (Quota)? → Mark key, rotate
├─ 400 (Invalid)? → Mark key, rotate
└─ 500 (Server)? → Retry next key

Level 3: Response Parsing
├─ JSON parse error? → Log raw response, try text cleanup
├─ Missing fields? → Use empty strings as default
└─ Corrupted data? → Clean newlines, truncate length

Level 4: HTML Validation
├─ Missing <!DOCTYPE>? → Add it
├─ Missing <html>? → Wrap in tags
├─ Missing </body>? → Append closing tag
└─ Truncated? → Request completion from AI

Level 5: Agent Injection
├─ agentType file not found? → Load fallback agent.js
├─ Niche detection failed? → Use generic agent
└─ Color extraction failed? → Use niche-based default

Level 6: File System
├─ Folder creation failed? → Log error, continue
├─ Image save failed? → Continue without photo
└─ Asset copy failed? → Warn but don't block

```

---

## 📈 Performance Optimization

### Frontend (React 19)

```
Optimization                Implementation
────────────────────────────────────────────
Component memoization       useMemo() for expensive calcs
Lazy routes                 React.lazy() + Suspense
Image optimization          Lazy load kanban avatars
State splitting             Separate stores (leads, ui, auth)
Batch updates              Zustand action batching
Virtualization              Render only visible kanban cards
```

### Backend (Node.js)

```
Optimization                Implementation
────────────────────────────────────────────
Connection pooling          Express middleware
Caching                     Template metadata cache
Async/await                 Non-blocking I/O
Rate limiting               Per-key quota tracking
Parallel requests           Promise.all() for batch
File streaming              For large image uploads
```

---

## 🎯 Monitoring & Observability

### Logs Captured

```javascript
// Agent Injection Logs
agentLogs = [
  { timestamp: "12:34:56", level: "info", message: "🚀 Starting AI Agent injection" },
  { timestamp: "12:34:56", level: "debug", message: "Agent directory exists" },
  { timestamp: "12:34:57", level: "success", message: "🦷 ODONTOLOGIA/ESTÉTICA detected" },
  { timestamp: "12:34:57", level: "success", message: "Color extracted: #B8860B" },
  { timestamp: "12:34:58", level: "success", message: "✅ Injected before </body>" },
]

// Key Status Tracking
KEY_STATUS = [
  { index: 0, key: "AIzaSy...", status: "working", lastUsed: "2026-03-22T12:34:00", errorCount: 0 },
  { index: 1, key: "AIzaSy...", status: "exhausted", lastUsed: "2026-03-22T12:30:00", errorCount: 3 },
]

// Activity Feed
activity_log = [
  { action: "site_generated", lead: "Carolina Jory", timestamp: "2026-03-22T12:35:00" },
  { action: "agent_injected", lead: "Carolina Jory", timestamp: "2026-03-22T12:35:05" },
  { action: "site_published", lead: "Carolina Jory", timestamp: "2026-03-22T12:38:00" },
]
```

---

## 📚 Technology Decision Rationale

| Choice | Alternative | Why This One |
|--------|-----------|-------------|
| **Gemini API** | OpenAI GPT-4 | Faster iteration, lower cost, Google's quality |
| **Zustand** | Redux, Context | Minimal boilerplate, fast updates, small bundle |
| **dnd-kit** | React-Beautiful | Modern, accessible, performant drag-drop |
| **Vite** | Create React App | 10x faster builds, true ESM, instant HMR |
| **Supabase** | Firebase | PostgreSQL power, real-time subs, RLS |
| **GitHub Actions** | Jenkins, CircleCI | Free, integrated, simple YAML |
| **Tailwind** | Bootstrap, CSS-in-JS | Utility-first, zero CSS runtime, type-safe |

---

## 🔮 Future Roadmap

```
Q2 2026: Multi-Agent Orchestration
├─ Agent coordination framework
├─ Cross-agent context sharing
└─ Complex workflow automation

Q3 2026: Advanced Analytics
├─ Predictive lead scoring
├─ Churn risk detection
└─ Revenue forecasting

Q4 2026: Voice Integration
├─ Voice-activated site generation
├─ Audio logs in activity feed
└─ Voice-based agent refinement

Q1 2027: Enterprise Features
├─ SSO/OAuth integration
├─ Multi-workspace support
├─ Advanced RBAC
└─ Audit logging
```

---

**For implementation questions, reach out on LinkedIn.**
