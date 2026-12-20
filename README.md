<div align="center">

<img src="assets/profile.jpeg" alt="Raj Kapadia" width="144" height="144" />

# Raj Kapadia

### AI Agent & Applied LLM Engineer · Founder of TrishiAI · Creator of Calorie Buddy AI

I build production AI agents, conversational systems, and full-stack AI products with Python, TypeScript, OpenAI, LangGraph, FastAPI, PostgreSQL, and Docker.

[![Portfolio](https://img.shields.io/badge/Portfolio-rajkapadia.com-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rajkapadia.com)
[![TrishiAI](https://img.shields.io/badge/TrishiAI-AI_Agent_Company-1d4ed8?style=for-the-badge&logo=openai&logoColor=white)](https://www.trishiai.com)
[![Calorie Buddy AI](https://img.shields.io/badge/Calorie_Buddy_AI-Live_Product-16a34a?style=for-the-badge&logo=telegram&logoColor=white)](https://caloriebuddy.trishiai.com)
[![Real Estate AI](https://img.shields.io/badge/Real_Estate_AI-AI_Sales_Agent-ea580c?style=for-the-badge&logo=homeassistant&logoColor=white)](https://realestateai.trishiai.com)
[![Customer Support](https://img.shields.io/badge/Customer_Support-TrishiAI_Platform-7c3aed?style=for-the-badge&logo=livechat&logoColor=white)](https://customersupport.trishiai.com)

[![GitHub](https://img.shields.io/badge/GitHub-RajKKapadia-181717?style=flat-square&logo=github)](https://github.com/RajKKapadia)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rajkkapadia-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/rajkkapadia/)
[![X](https://img.shields.io/badge/X-@RaajKapadia-000000?style=flat-square&logo=x)](https://x.com/RaajKapadia)
[![YouTube](https://img.shields.io/badge/YouTube-@rajkkapadia-FF0000?style=flat-square&logo=youtube)](https://www.youtube.com/channel/UCOT01XvBSj12xQsANtTeAcQ)

</div>

## What I am building

### [Calorie Buddy AI](https://caloriebuddy.trishiai.com)

**Creator and lead developer** of a Telegram-first AI nutrition coach that turns everyday conversations into calorie, macro, and workout tracking, with no separate app to install.

- **Log naturally:** describe a meal in your own words, send a food photo or workout screenshot, or record a voice note.
- **Approval before logging:** the bot shows its calorie and macro estimate and saves nothing until you confirm or adjust it.
- **Progress on demand:** daily goal status, weekly and monthly summaries, and a weight journey, through commands or plain questions.
- **Personal reminders:** one-time, daily, or relative ("in 20 minutes") reminders scheduled in your profile timezone, with change-time, skip-today, and stop controls in `/reminders`.
- **Personalized memory:** a background worker uses an extraction agent to save facts the user states explicitly (food preferences, motivations, and how they like to be coached) into Qdrant, so the coach remembers them across conversations. Live extraction evals check it.
- **Nutrition MCP server:** an optional read-only MCP service with Telegram Login OAuth lets a compatible AI client read daily calories, macros, and targets; individual food entries need separate approval, and `/connections` revokes access.
- **Habit features:** logging streaks, opt-in country leaderboards under a public alias, private weekly recaps, milestone recognition, and in-chat product announcements.
- **Free plan:** 10 AI messages every day, enforced before any media or AI work, with shared database-backed request budgets.
- **Architecture:** pnpm + Turborepo monorepo with a grammY Telegram bot, reminder and memory workers, a public Next.js site, a protected admin dashboard, shared Drizzle/PostgreSQL packages, Redis, Qdrant, and Docker Compose, with a separate least-privilege database role per service.

`TypeScript` `OpenAI Agents SDK` `grammY` `MCP` `Next.js` `PostgreSQL` `Drizzle` `Redis` `Qdrant` `Docker`

[Explore the product](https://caloriebuddy.trishiai.com) · [Open the Telegram bot](https://t.me/CalorieBuddyAI_Bot)

### [Real Estate AI](https://realestateai.trishiai.com)

A multi-tenant project catalog and 24/7 AI sales assistant for real estate builders, starting in Gujarat. Buyers message after office hours; RealEstateAI answers instantly and hands the sales team a confirmed callback.

- **One agent, four channels:** a website chat widget (one script tag), WhatsApp Cloud API, Instagram DMs, and Facebook Messenger, with the same answers everywhere.
- **Grounded answers:** configurations, prices, location, amenities, and brochures come only from the builder's published project data. Brochures go out as approved download links that expire after 24 hours.
- **Voice in, voice out:** the worker transcribes buyer voice notes on social channels, runs the same agent, and replies with generated audio. English, Hinglish, and other languages are supported.
- **Confirmed callbacks:** a lead moves from Potential to Callback or Site visit only after the buyer confirms with a one-time code. AI conversation summaries capture property type, BHK, preferred areas, and budget.
- **Sales team workspace:** salesperson accounts, a shared lead list, dated follow-up comments, replies from the dashboard inside the 24-hour window, and password-confirmed phone reveals recorded in an activity log.
- **Security:** Cloudflare Turnstile on the widget, TOTP for admin sign-in, an audit log, encrypted Meta credentials with key rotation, least-privilege database roles, an isolated no-network voice decoder, strict CSP headers, retention rules, and one-click buyer data erasure.
- **Buyer agent evaluation:** a scripted eval suite runs multi-turn buyer scenarios against a synthetic catalog and produces an HTML report with baseline regression tracking.
- **Free 30-day pilot** on one project; plans start at ₹14,500 per month per builder with all channels included.

`TypeScript` `Next.js` `OpenAI Agents SDK` `Better Auth` `PostgreSQL` `Drizzle` `Redis` `S3` `Docker`

[Explore Real Estate AI](https://realestateai.trishiai.com) · [Book a 15-minute demo](https://calendly.com/rajkapadia/15mins)

### [Customer Support Platform](https://customersupport.trishiai.com)

**Support Workspace**, an AI customer support platform for online stores and service businesses. An AI agent replies on the website and messaging apps using the merchant's own documents, products, and offers, and a person can step into the same chat at any time.

- **Four channels, one inbox:** an embeddable website chat widget plus WhatsApp Cloud API, Messenger, and Instagram, with a live inbox, filters, contact tags, and the 24-hour reply window shown on every chat.
- **Answers from the merchant's records:** policy answers come from uploaded PDFs with file and page citations (Qdrant vector search); prices, variants, and live stock come from Shopify or a manual catalog; coupon codes are offered only while they are valid.
- **Human takeover:** when the answer isn't in the data, or a customer asks for a person, the chat is flagged **Needs reply**. Taking over stops the AI mid-reply; **Return to AI** hands it back. On-demand summaries help with long chats.
- **Files and media:** customers can send images, PDFs, and MP4s up to 15 MB, scanned by ClamAV and routed to a human rather than the AI. An approved media library is available for agent replies.
- **Security and privacy:** an isolated workspace per business, mandatory two-step sign-in, owner-assisted recovery, an audit log, encrypted Shopify and Meta credentials, signed webhooks, five-minute private file links, retention controls, and per-chat data deletion.
- **AI controls:** OpenAI Agents SDK with daily call and spend budgets, `store: false`, contact form values and attachments kept out of prompts, and customer messages treated as data rather than instructions.
- **Architecture:** a Bun and TypeScript API, a pg-boss worker, React admin and widget apps, PostgreSQL with Drizzle, Qdrant, ClamAV, Caddy, and Docker Compose, plus an Astro marketing site.

`TypeScript` `Bun` `OpenAI Agents SDK` `React` `PostgreSQL` `pg-boss` `Qdrant` `Shopify` `Meta APIs` `Docker`

[Explore the Customer Support Platform](https://customersupport.trishiai.com)

### [TrishiAI](https://www.trishiai.com)

I founded TrishiAI (Trishi Infotech Pvt Ltd, Gandhinagar, Gujarat) to design, ship, and improve enterprise AI agents and conversational products for support, operations, and customer experience, for teams in India and worldwide.

- **AI agent development:** retrieval, tool use, guardrails, and evaluations built around a real business workflow.
- **Google conversational platforms:** Conversational Agents (Dialogflow CX), Dialogflow ES to CX migration, Agent Assist, CX Agent Studio, and Google Agent Builder.
- **Support and CX automation:** case deflection, triage, routing, live-agent assist, and operational handoff.
- **Use cases:** customer support automation, operations copilots, sales and lead qualification, and internal knowledge assistants.
- **Delivery process:** Discover → Architect → Build → Launch and improve.
- **Own products:** Calorie Buddy, RealEstateAI, and the Customer Support Platform run the same agent, channel, and voice patterns TrishiAI delivers for clients.
- **Company site:** Next.js 16 and Tailwind CSS, with dedicated service and product pages, schema.org structured data, generated Open Graph images, and a sitemap.

[Explore TrishiAI](https://www.trishiai.com) · [Book a discovery call](https://calendly.com/rajkapadia/15mins)

### [Portfolio website: rajkapadia.com](https://rajkapadia.com)

My personal site for AI consulting, where I help founders and product teams turn AI prototypes into reliable agents and workflows across WhatsApp, Telegram, web apps, databases, and cloud infrastructure.

- **Consulting services:** AI agent systems, LLM applications, conversational AI, and full-stack AI products.
- **Ways to work together:** prototype-to-production audits, end-to-end AI product builds, webhook and chatbot systems, and LLM workflow rescue.
- **Selected work, recent YouTube tutorials, and courses** in one place, with a contact form, WhatsApp contact, and a direct booking link.
- **Free resources library:** source code, project files, and tutorial assets unlocked by email, with consent-based newsletter signup and one-click unsubscribe.
- Built with Next.js 16, React 19, Tailwind CSS, Framer Motion, light and dark themes, Zod-validated API routes, and Google Sheets as a lightweight lead store.

[Visit rajkapadia.com](https://rajkapadia.com) · [Free resources](https://www.rajkapadia.com/resources) · [Book a consulting call](https://topmate.io/raj_kapadia/522909)

## Selected engineering work

### [YouTube Animation Generator](https://github.com/RajKKapadia/youtube-animation-generator)

A TypeScript and Remotion CLI for grounded narrated videos and editor-ready animation overlays. It combines structured planning, optional cited research, local voice synthesis, source-backed charts, deterministic media handling, and native 16:9 and 9:16 rendering.

`TypeScript` `Remotion` `OpenAI` `Structured Outputs` `Local TTS`

### [AI Invoice Processing Backend](https://github.com/RajKKapadia/ai-invoice-processing-backend)

A multimodal invoice workflow with deterministic financial validation, durable LangGraph checkpoints, background processing, and human approval or correction. The model extracts data; application rules decide whether an invoice is safe to auto-approve.

`Python` `FastAPI` `LangGraph` `Celery` `PostgreSQL` `MinIO`

### [YouTube AI Knowledge Base](https://github.com/RajKKapadia/youtube-ai-knowledge-base)

A Dockerized ingestion and retrieval backend that transcribes YouTube videos locally, indexes timestamped chunks, and returns grounded search results or answers with direct source links.

`Python` `FastAPI` `Celery` `Whisper` `Qdrant` `PostgreSQL`

### [Same Agent in Three Frameworks](https://github.com/RajKKapadia/LangGraph-vs-Google-ADK-vs-OpenAI-Agents-SDK)

The same task-manager agent implemented with OpenAI Agents SDK, LangGraph, and Google ADK while sharing one tool layer and task store. This makes the orchestration differences concrete and comparable.

`OpenAI Agents SDK` `LangGraph` `Google ADK` `Python`

### [AI Agent Platform](https://github.com/RajKKapadia/ai-agent-platform)

A full-stack platform for creating and operating AI agents with RAG, MCP tool integrations, encrypted credentials, user and admin applications, and a PostgreSQL-backed runtime.

`TypeScript` `Next.js` `Express` `MCP` `PostgreSQL` `Turborepo`

### [WhatsApp + Google Conversational Agents](https://github.com/RajKKapadia/Google-Conversational-Agents-WhatsApp-Python)

A FastAPI webhook system connecting WhatsApp with Google Conversational Agents and Gemini. Redis-backed background processing lets Meta webhooks return immediately while conversational work continues safely.

`Python` `FastAPI` `WhatsApp` `Dialogflow CX` `Gemini` `Redis`

## Experience and proof

| | |
|---|---|
| **7+ years** | Building production software and AI systems |
| **100+ chatbots** | Delivered across Dialogflow ES and CX for clients worldwide |
| **5 developers led** | AI/ML product delivery across LLM, NLP, and computer-vision systems |
| **1.2K+ students** | Applied chatbot courses and practical AI education |

- Former AI/ML Team Lead at Let's Enkindle, leading end-to-end LLM, text-to-SQL, image-search, and deep-learning delivery.
- Former Assistant Professor with more than six years of teaching experience.
- Independent consultant delivering AI agents, chatbots, APIs, automations, and full-stack products for global clients.

## Technical focus

- **AI agents and LLM systems:** OpenAI Agents SDK, LangGraph, Google ADK, tool calling, RAG, structured outputs, evaluations, and guardrails.
- **Backend and asynchronous systems:** FastAPI, Node.js, Celery, ARQ, Redis, PostgreSQL, Qdrant, webhooks, and background workers.
- **Full-stack product engineering:** Next.js, React, TypeScript, Tailwind CSS, shadcn/ui, Drizzle, authentication, dashboards, and APIs.
- **Applied ML:** PyTorch, TensorFlow, NLP, computer vision, object detection, and image-similarity search.
- **Deployment:** Docker, Docker Compose, GCP, AWS, Linux, reverse proxies, and production runbooks.

## Teaching and content

I share practical AI engineering, chatbot, LLM, and agent-development walkthroughs on [YouTube](https://www.youtube.com/channel/UCOT01XvBSj12xQsANtTeAcQ) and teach through my Udemy courses:

- [Master Voice AI Applications: GPT Live, WebRTC & Twilio](https://www.udemy.com/course/master-voice-ai-applications-gpt-live-webrtc-twilio/) (new)
- [Master Dialogflow CX: Build Engaging Chatbots](https://www.udemy.com/course/master-dialogflow-cx-build-engaging-chatbots-2025)
- [Master Google Dialogflow ES: Build Smart Chatbots](https://www.udemy.com/course/master-google-dialogflow-build-smart-chatbots)

## Connect

- Portfolio website: [rajkapadia.com](https://rajkapadia.com)
- Company: [trishiai.com](https://www.trishiai.com)
- Products: [caloriebuddy.trishiai.com](https://caloriebuddy.trishiai.com) · [realestateai.trishiai.com](https://realestateai.trishiai.com) · [customersupport.trishiai.com](https://customersupport.trishiai.com)
- X: [@RaajKapadia](https://x.com/RaajKapadia)
- LinkedIn: [linkedin.com/in/rajkkapadia](https://www.linkedin.com/in/rajkkapadia/)
- YouTube: [youtube.com/@rajkkapadia](https://www.youtube.com/channel/UCOT01XvBSj12xQsANtTeAcQ)
- Email: [raajforyou@gmail.com](mailto:raajforyou@gmail.com)

I am open to AI-agent, conversational-AI, and full-stack LLM product engagements.
