# 📤 Publishing to GitHub (Public Repo Strategy)

## ✅ Pre-Flight Checklist

### 1. Verify No Secrets in Code

```bash
# Search for any exposed API keys
grep -r "AIzaSy" src/ server.mjs
grep -r "supabase_" src/
grep -r "sk-" src/
grep -r "ghp_" src/

# If anything found: STOP and remove before pushing
```

### 2. Update `.gitignore`

```bash
# Copy strict gitignore
cp .gitignore_strict .gitignore

# Verify it works
git check-ignore -v src/**/*.tsx  # Should show nothing (files allowed)
git check-ignore -v .env           # Should show ".env" (excluded)
```

### 3. Check Current Git Status

```bash
git status

# You should see:
# - Untracked: README_PUBLIC.md, ARCHITECTURE.md, .gitignore_strict
# - No actual code being committed
```

---

## 📋 What Gets Published to GitHub

### ✅ PUBLIC (Include in repo)
```
leadfactory/
├── README_PUBLIC.md         ← Rename to README.md
├── ARCHITECTURE.md          ← System design docs
├── GITHUB_SETUP.md          ← This file
├── LICENSE                  ← Proprietary notice
├── package.json             ← Dependencies (no secrets)
├── tsconfig.json            ← TypeScript config
├── vite.config.ts           ← Build config (no secrets)
├── .gitignore               ← Exclude secrets
└── docs/
    ├── API_ENDPOINTS.md     ← API documentation
    └── DEPLOYMENT.md        ← Deployment guide
```

### 🔐 PRIVATE (Excluded from repo)
```
leadfactory/
├── .env                     ← API keys (never commit)
├── src/                     ← Full code (private)
├── server.mjs               ← Backend code (private)
├── deploy/                  ← Build artifacts (too large)
├── dist/                    ← Build output (too large)
└── node_modules/            ← Dependencies (regenerate)
```

---

## 🚀 Step-by-Step Setup

### Step 1: Create GitHub Repository

```bash
# Go to github.com/new
# Create repo: "leadfactory"
# Description: "Autonomous AI Sales OS with Site Generator"
# Visibility: PUBLIC
# Initialize with: ❌ No README, .gitignore, license (we'll add ours)
# Click "Create repository"
```

### Step 2: Rename README

```bash
# Move public readme to main
mv README_PUBLIC.md README.md

# Verify
git status  # Should show: "modified: README.md"
```

### Step 3: Add License (Proprietary)

```bash
# Create LICENSE file
cat > LICENSE << 'EOF'
PROPRIETARY AND CONFIDENTIAL

This software is proprietary and confidential.
Unauthorized copying or modification is prohibited.

© 2026 Sérgio Fantin. All rights reserved.

Source code access granted only to qualified employers
and authorized personnel via direct request.

For inquiries: [your linkedin or email]
EOF

git add LICENSE
```

### Step 4: Configure Git Remote

```bash
# From your local repo
cd d:\PROJETOS_7DEOUROS\LeadFactory

# Add GitHub remote
git remote add origin https://github.com/YOUR_USERNAME/leadfactory.git

# Verify
git remote -v
# Should show: origin  https://github.com/YOUR_USERNAME/leadfactory.git
```

### Step 5: First Push (Careful!)

```bash
# Before pushing, verify ONLY safe files
git status

# You should see:
# - new file: README.md
# - new file: ARCHITECTURE.md
# - new file: LICENSE
# - new file: .gitignore
# - new file: GITHUB_SETUP.md

# NO code files, NO .env, NO deploy/

# If you see src/ or server.mjs, STOP:
git reset HEAD src/ server.mjs deploy/

# Then push
git branch -M main
git push -u origin main
```

### Step 6: Verify GitHub Repo

Visit: `https://github.com/YOUR_USERNAME/leadfactory`

Should see:
- ✅ README.md (shows architecture overview)
- ✅ ARCHITECTURE.md (detailed technical design)
- ✅ LICENSE (proprietary notice)
- ✅ package.json
- ✅ tsconfig.json
- ✅ vite.config.ts
- ❌ NO code in src/
- ❌ NO .env
- ❌ NO deploy/

---

## 🔒 Security Verification

### Command to verify no secrets exposed

```bash
# Check if any commits contain secrets
git log -p --all -S "AIzaSy" | head -20

# If output: your secrets are exposed (need to purge history)
# If no output: safe to push
```

### If secrets are already in history, purge them:

```bash
# This rewrites history (only if not pushed yet)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# Then force push
git push -f origin main
```

---

## 📝 GitHub Profile Setup

### Add to Profile README

```markdown
## 🤖 Recent Project: LeadFactory

**Autonomous AI Sales OS** - Demonstrates advanced AI orchestration,
full-stack architecture, and LLM integration.

**Architecture:**
- Frontend: React 19 + TypeScript + Zustand
- Backend: Node.js + Express + Gemini API
- Database: Supabase (PostgreSQL)
- Deployment: GitHub Actions + Hostinger FTP

**Key Features:**
- AI-powered website generation in <30s
- Multi-agent niche specialization
- Real-time Kanban pipeline management
- Zero-touch CI/CD automation

🔗 [View Repository](https://github.com/YOUR_USERNAME/leadfactory)

*Source code available upon request for serious inquiries.*
```

### Add to Bio
```
🤖 AI Systems Architect
📊 Building autonomous agentic workflows
🔗 [LinkedIn](linkedin.com/in/...)
```

---

## 💬 LinkedIn Integration

### Post Template

```
🚀 Just published my LeadFactory architecture on GitHub.

This isn't another CRM. It's a production-grade system
demonstrating autonomous AI orchestration.

What's inside:
• React 19 + TypeScript (full-stack type safety)
• Google Gemini API (multi-key rotation + prompt engineering)
• Supabase real-time (PostgreSQL + subscriptions)
• GitHub Actions (zero-touch deployment)
• Specialized AI agents (niche-aware behavior)

The result: 3-4 hours of manual work eliminated per prospect.

Repository: [GitHub link]
Full source available upon request.

Let's talk about building production AI systems. 🤖

#AI #Architecture #React #FullStack #SoftwareEngineering
```

---

## 🎯 FAQ for Recruiters

### Q: Why is the code private?

**A:** The implementation is proprietary, but I'm happy to walk any serious
employer through the architecture, patterns, and design decisions. This demonstrates:
- Ability to explain complex systems
- Confidence in technical decisions
- Professionalism about IP

### Q: Can I see the actual code?

**A:** Absolutely. DM me on LinkedIn with your company info, and I'll provide
access or schedule a technical deep-dive session.

### Q: Is this production-ready?

**A:** Yes. The architecture is designed for scale:
- Type-safe throughout (TypeScript strict mode)
- Error handling with 7-level fallback chain
- Multi-key rotation for API redundancy
- Automated CI/CD pipeline
- Observability built-in (structured logging)

---

## 🔄 Updating the Repo (After Initial Push)

### Only Safe to Add:

```bash
# Documentation
git add docs/

# Configuration (no secrets)
git add vite.config.ts tsconfig.json package.json

# Public examples (safe code snippets)
git add examples/

# NEVER add:
git add src/         # Code is private
git add server.mjs   # Backend is private
git add .env*        # Secrets
```

### Commit message

```bash
git commit -m "docs: update architecture diagrams and API documentation"
```

---

## 📞 Contact Template for Recruiters

```
Hi! Thanks for checking out LeadFactory.

The full source code is available for technical interviews
and serious employment discussions.

Here's what I built:
1. Autonomous AI agent orchestration (Gemini API)
2. Real-time sales pipeline (React + Zustand)
3. Zero-touch deployment automation (GitHub Actions)
4. Advanced prompt engineering (15+ structured data extraction)

I'm looking for roles in:
- AI Systems Architecture
- Fullstack with AI integration
- Technical Leadership

Let's talk about how this architecture scales to enterprise. 🚀
```

---

## ✅ Final Checklist

- [ ] `.gitignore` updated with `.gitignore_strict`
- [ ] `README.md` renamed from `README_PUBLIC.md`
- [ ] `ARCHITECTURE.md` created
- [ ] `LICENSE` file added (proprietary)
- [ ] `.env` verified NOT in staging
- [ ] `src/` verified NOT in staging
- [ ] `server.mjs` verified NOT in staging
- [ ] GitHub repo created (public)
- [ ] Remote URL configured
- [ ] First push successful
- [ ] LinkedIn post scheduled
- [ ] GitHub profile updated

---

**You're ready to publish! 🚀**
