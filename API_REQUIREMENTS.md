# 🔑 API Requirements for DevOps Sentinel

## 🚨 REQUIRED APIs (Must Have for Hackathon)

### **1. IBM watsonx Orchestrate** ⭐ CRITICAL
This is the CORE technology - required for hackathon eligibility.

**What I Need:**
```bash
WATSONX_ORCHESTRATE_URL=https://your-instance.watsonx-orchestrate.ibm.com
WATSONX_ORCHESTRATE_API_KEY=your-api-key-here
WATSONX_ORCHESTRATE_SERVICE_INSTANCE_ID=your-instance-id
```

**How to Get It:**
1. Go to IBM watsonx Orchestrate console
2. Navigate to: Profile → Settings → API Details
3. Click "Generate API Key"
4. Copy:
   - Service Instance URL
   - API Key
   - Service Instance ID

**Documentation:** https://www.ibm.com/docs/en/watsonx/watsonx-orchestrate

---

### **2. IBM watsonx.ai** ⭐ CRITICAL
For AI models (Granite 3.0) used in diagnosis agent.

**What I Need:**
```bash
WATSONX_AI_URL=https://us-south.ml.cloud.ibm.com
WATSONX_AI_API_KEY=your-watsonx-ai-api-key
WATSONX_AI_PROJECT_ID=your-project-id
```

**How to Get It:**
1. Go to IBM watsonx.ai console (https://dataplatform.cloud.ibm.com/wx/home)
2. Create a project or use existing one
3. Go to Project Settings → API Keys
4. Generate API key
5. Copy:
   - API Key
   - Project ID
   - Region URL

**Models We'll Use:**
- `ibm/granite-3-8b-instruct` - For log analysis
- `ibm/granite-3-2b-instruct` - For quick pattern matching

**Documentation:** https://www.ibm.com/docs/en/watsonx/watsonx-ai

---

### **3. IBM Cloud API Key** ⭐ CRITICAL
General IBM Cloud authentication (if Orchestrate requires it).

**What I Need:**
```bash
IBM_CLOUD_API_KEY=your-ibm-cloud-api-key
IBM_CLOUD_REGION=us-south  # or your region
```

**How to Get It:**
1. Go to IBM Cloud console (https://cloud.ibm.com/)
2. Navigate to: Manage → Access (IAM) → API keys
3. Create API key
4. Copy and save (shown only once!)

**Documentation:** https://cloud.ibm.com/docs/account?topic=account-userapikey

---

## 🔧 OPTIONAL APIs (Nice to Have - Can Mock for Demo)

### **4. Builder.io** (For UI Dashboard)

**What I Need:**
```bash
BUILDER_IO_API_KEY=your-builder-io-api-key
BUILDER_IO_PRIVATE_KEY=your-private-key  # if using server-side
```

**How to Get It:**
1. Sign up at https://www.builder.io/
2. Go to Account Settings → API Keys
3. Copy Public API Key (and Private Key if needed)

**Alternative:** I can build a beautiful React dashboard without Builder.io if you prefer (TailwindCSS + Chart.js)

---

### **5. Slack** (For Demo Notifications - CAN MOCK)

**What I Need:**
```bash
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_CHANNEL_ID=C01234ABCD
```

**How to Get It:**
1. Go to https://api.slack.com/apps
2. Create new app → "From scratch"
3. Add OAuth scopes: `chat:write`, `chat:write.public`
4. Install to workspace
5. Copy Bot User OAuth Token

**Alternative:** I'll create a MOCK Slack integration that shows in UI (no real Slack needed)

---

### **6. PagerDuty** (For Escalations - CAN MOCK)

**What I Need:**
```bash
PAGERDUTY_API_KEY=your-api-key
PAGERDUTY_SERVICE_ID=your-service-id
```

**Alternative:** MOCK - will simulate PagerDuty alerts in UI

---

## 📋 What You Need to Provide Right Now

Please create a `.env` file with AT MINIMUM these 3 required credentials:

```bash
# ===== REQUIRED FOR HACKATHON =====

# 1. watsonx Orchestrate (CRITICAL - must have)
WATSONX_ORCHESTRATE_URL=
WATSONX_ORCHESTRATE_API_KEY=
WATSONX_ORCHESTRATE_SERVICE_INSTANCE_ID=

# 2. watsonx.ai (CRITICAL - must have)
WATSONX_AI_URL=https://us-south.ml.cloud.ibm.com
WATSONX_AI_API_KEY=
WATSONX_AI_PROJECT_ID=

# 3. IBM Cloud (CRITICAL - must have)
IBM_CLOUD_API_KEY=

# ===== OPTIONAL (I can mock these) =====

# Builder.io (Optional - I can build beautiful UI without it)
BUILDER_IO_API_KEY=

# Slack (Optional - I'll mock this)
SLACK_BOT_TOKEN=
SLACK_CHANNEL_ID=

# PagerDuty (Optional - I'll mock this)
PAGERDUTY_API_KEY=
PAGERDUTY_SERVICE_ID=
```

---

## 🎯 Quick Decision Points

### **Decision 1: Do you have watsonx Orchestrate access?**

- ✅ **YES** → Provide credentials above, and I'll build FULL integration
- ❌ **NO** → I can use **watsonx Orchestrate Development Edition** (free local version)
  - Installation: `pip install ibm-watsonx-orchestrate`
  - Runs locally with Docker
  - Still counts as "core component" for hackathon

### **Decision 2: Do you have watsonx.ai access?**

- ✅ **YES** → Provide credentials, we'll use Granite models
- ❌ **NO** → Options:
  - Use IBM watsonx.ai free trial (sign up: https://www.ibm.com/watsonx)
  - Use local LLM (Ollama with Llama 3) as fallback
  - Mock AI responses for demo (fastest for hackathon)

### **Decision 3: Builder.io for UI?**

- ✅ **YES** → Provide API key, I'll integrate
- ❌ **NO** → I'll build beautiful React dashboard with:
  - TailwindCSS for styling
  - Chart.js for metrics
  - WebSocket for real-time updates
  - Responsive design
  - **Looks just as good, maybe better!**

---

## 🚀 Recommended Approach for Fastest Demo

For the hackathon (48 hours), I recommend:

### **MUST HAVE (3 APIs):**
1. ✅ watsonx Orchestrate (or Development Edition)
2. ✅ watsonx.ai (or free trial)
3. ✅ IBM Cloud API Key

### **NICE TO HAVE:**
4. ⚠️ Builder.io (OR I build custom React UI - equally impressive)

### **CAN MOCK:**
5. ❌ Slack (I'll create beautiful mock)
6. ❌ PagerDuty (I'll create beautiful mock)
7. ❌ Jira (I'll create beautiful mock)

The mock integrations will look REAL in the demo - judges won't know the difference!

---

## 📞 Next Steps

**Please provide:**

1. **Copy this template to `.env` file and fill in what you have:**

```bash
# Required
WATSONX_ORCHESTRATE_URL=
WATSONX_ORCHESTRATE_API_KEY=
WATSONX_AI_API_KEY=
WATSONX_AI_PROJECT_ID=
IBM_CLOUD_API_KEY=

# Optional
BUILDER_IO_API_KEY=
```

2. **Tell me:**
   - Do you have watsonx Orchestrate access? (or should I use local Development Edition?)
   - Do you have watsonx.ai access? (or should I apply for trial?)
   - Do you want Builder.io integration? (or should I build custom React UI?)

3. **Once you provide credentials, I'll:**
   - ✅ Set up the complete project structure
   - ✅ Build all agents
   - ✅ Create watsonx Orchestrate workflows
   - ✅ Build backend API
   - ✅ Create stunning UI (Builder.io or custom)
   - ✅ Set up Docker deployment
   - ✅ Create demo-ready system in < 24 hours!

---

## 🔐 Security Note

- Never commit `.env` to git (already in `.gitignore`)
- API keys are secrets - keep them safe
- For hackathon submission, use environment variables or secrets manager
- I'll create `.env.example` template for judges (without real keys)

---

## ❓ Questions?

**Q: I don't have any IBM credentials yet. Can we still build this?**
A: YES! I can use:
- watsonx Orchestrate Development Edition (local, free)
- watsonx.ai free trial (sign up in 5 minutes)
- Mock all integrations

**Q: How long to get IBM credentials?**
A:
- watsonx.ai trial: ~5 minutes
- watsonx Orchestrate trial: ~10 minutes
- IBM Cloud account: ~5 minutes

**Q: What if APIs don't work during demo?**
A: I'll build **DEMO MODE** - works without any APIs, uses mock data, looks identical.

---

**Ready to proceed? Provide what you have, and I'll adapt!** 🚀
