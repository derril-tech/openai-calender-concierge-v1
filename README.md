# 📅 CalendarConcierge
**Powered by OpenAI GPT-4.1 + Google Calendar API**


🌐 **[View Live Application](https://openai-calender-concierge.vercel.app/)**

> **End the email scheduling chaos. Paste your email thread, watch AI draft a polite reply with smart meeting time proposals—all while respecting your calendar.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991.svg)](https://openai.com/)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)
[![Railway](https://img.shields.io/badge/API-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

CalendarConcierge is an intelligent email scheduling assistant that uses **OpenAI's GPT-4.1** to:

1. **Analyze Email Threads** — Understand context, participants, and scheduling intent
2. **Draft Perfect Replies** — Generate polite, professional responses matching your preferred tone
3. **Propose Smart Time Slots** — Suggest 2-4 conflict-free meeting times spread across business days
4. **Respect Your Calendar** — Optional Google Calendar integration to avoid double-booking

All delivered through a beautiful, single-page interface with real-time AI streaming—no page reloads, just elegant state transitions.

---

## 🎯 Core Features

### 🤖 **AI-Powered Drafting**
- **Real-Time Streaming** — Watch AI compose your reply character-by-character
- **OpenAI GPT-4.1-mini** — Latest model for intelligent, context-aware responses
- **Tone Selection** — Professional, Friendly, Casual, Brief, or Enthusiastic
- **Multi-Language** — Generate replies in 13+ languages (English, Spanish, French, German, etc.)

### 📅 **Intelligent Scheduling**
- **Smart Time Slots** — AI proposes 2-4 optimal meeting times
- **Google Calendar Sync** — Connect to see real availability and avoid conflicts
- **Timezone Aware** — Proper handling across time zones
- **Interactive Slot Picker** — Select/deselect slots with visual feedback

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth React 19 state-driven transitions
- **Dark/Light Mode** — Animated theme transitions using CSS View Transitions API
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Voice Input** — Speak your email context using Web Speech API
- **Streaming Display** — Live typing animation as AI generates text

### 📱 **Full Feature Set**

| Feature | Description |
|---------|-------------|
| 🎯 **Email Templates** | Quick-start with common scheduling scenarios |
| 📝 **Streaming Responses** | Watch AI think in real-time |
| 📅 **Interactive Slots** | Click to select preferred time slots |
| 🎤 **Voice Input** | Dictate your email context |
| 💾 **Conversation History** | View and reference past interactions |
| 📋 **One-Click Copy** | Copy reply with selected slots to clipboard |
| 🔗 **Google Calendar** | Real-time free/busy checking |
| ✉️ **Gmail Draft** | Create draft directly in Gmail |
| 🌍 **Multi-Language** | 13+ language output options |
| 🎭 **Tone Selector** | Match your communication style |
| 🗃️ **Database Status** | Live Supabase connectivity indicator |
| 🌓 **Animated Themes** | Smooth dark/light mode transitions |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Framer Motion** | Smooth animations |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **OpenAI SDK** | GPT-4.1-mini integration |
| **Server-Sent Events** | Real-time streaming responses |
| **Pydantic v2** | Data validation |

### **Data & Services** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |
| **RPC Functions** | Secure database access |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **OpenAI** | GPT-4.1-mini for intelligent drafting |
| **Google Calendar** | Free/busy availability checking |
| **Gmail API** | Draft creation |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│      Email Thread + Preferences (Tone, Language, Slots)     │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 OPENAI GPT-4.1 PROCESSING                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Thread     │  │   Reply      │  │    Slot      │      │
│  │  Analysis    │──│  Generation  │──│  Proposal    │      │
│  │ (Context)    │  │   (Tone)     │  │ (Calendar)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
│  Optional: Google Calendar free/busy integration            │
└─────────────────────────────────────────────────────────────┘
                      │
                      ▼  (Server-Sent Events - Real-time)
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Polished Email Reply (matching selected tone)            │
│  • 2-4 Proposed Time Slots (conflict-free)                  │
│  • Thread Analysis (participants, intent)                   │
│  • Interactive Slot Selection                               │
│  • One-Click Copy to Clipboard                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Email Thread** — Paste your email conversation or click a template
2. **Set Preferences** — Choose timezone, meeting length, tone, and language
3. **Generate Reply** — Watch AI draft your response in real-time
4. **Select Time Slots** — Click the slots you want to include
5. **Copy & Send** — One-click copy to clipboard, paste in your email client

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Email Reply** | AI-generated response matching your selected tone |
| **Time Slots** | 2-4 proposed meeting times (click to select/deselect) |
| **Tool Indicators** | Email Parser, Calendar Check, GPT-4.1, Database status |
| **Copy Button** | Copies reply with only your selected slots |

### Pro Tips

- **Use Templates** — Quick-start with "Quick Sync", "Client Meeting", or "Interview" scenarios
- **Enable Streaming** — Watch AI think in real-time for a more engaging experience
- **Connect Google** — Sync calendar to automatically avoid conflicts
- **Select Slots** — Only selected slots appear in the copied reply
- **Try Voice Input** — Speak your email context instead of typing

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes
- 🖥️ **System** — Follows OS preference
- ✨ **Animated Transitions** — Smooth theme switching via View Transitions API

### Tone Options
- 💼 **Professional** — Formal business communication
- 😊 **Friendly** — Warm yet professional
- 🎉 **Enthusiastic** — Energetic and excited
- 📝 **Brief** — Concise and to-the-point
- 💬 **Casual** — Relaxed, colleague-to-colleague

### Language Options
- 🇺🇸 English • 🇪🇸 Spanish • 🇫🇷 French • 🇩🇪 German
- 🇮🇹 Italian • 🇵🇹 Portuguese • 🇳🇱 Dutch • 🇯🇵 Japanese
- 🇨🇳 Chinese • 🇰🇷 Korean • 🇸🇦 Arabic • 🇮🇳 Hindi • 🇷🇺 Russian

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Generation Time | ~3-8 seconds |
| Build Time | ~4 seconds |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |
| Touch Targets | 44px+ |

---

## 🛡️ Security

- ✅ No email content stored permanently (processed in-memory)
- ✅ Secure database access via RPC functions (schema not exposed)
- ✅ Google OAuth 2.0 for Calendar access
- ✅ API rate limiting via Redis
- ✅ CORS protection for all endpoints
- ✅ Environment variables for all secrets
- ✅ Human-in-the-loop (nothing auto-sent)

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:

- 🤖 **AI Integration** — OpenAI SDK, GPT-4.1, real-time streaming, prompt engineering
- ⚛️ **Modern React** — Next.js 16, React 19.2, App Router, Server Components
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic, SSE streaming
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, mobile-first
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔐 **Security** — OAuth 2.0, RPC functions, CORS, environment management
- 📱 **Mobile Development** — Touch optimization, bottom navigation, responsive layouts
- 🔧 **DevOps** — CI/CD, environment management, health monitoring

---

## 🙏 Acknowledgments

- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API
- **[Google](https://developers.google.com/calendar)** — Calendar API
- **[Supabase](https://supabase.com/)** — Database & auth
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components
- **[Framer Motion](https://www.framer.com/motion/)** — Smooth animations

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://openai-calender-concierge.vercel.app/) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
