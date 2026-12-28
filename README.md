### Hi, I'm Hemanth 👋

Forward Deployed Engineer in progress with 7+ years in infrastructure delivery and incident engineering, now building agentic AI systems (RAG, LangGraph agents, evals and guardrails).

## Pinned work

### 🔎 [JobRadar](https://github.com/hemanth10-bit/JobRadar): shipped AI job-matching product
Ranks jobs from 5 sources against your resume and explains why each one fits or doesn't.
- Two-stage pipeline: pgvector shortlists with Gemini embeddings, then an LLM on Groq scores only the shortlist, with a fallback model when the daily quota runs out
- Real users, with 7 production problems diagnosed, fixed and written up
- `TypeScript` `React` `Express` `Supabase` `pgvector` `Vercel`
- 🔗 [Live app](https://job-radar-orcin.vercel.app/)

### 🎧 [CloudServe Support Automation](https://github.com/hemanth10-bit/cloudserve-support-capstone): FDE capstone
First-line support that drafts cited replies and escalates anything risky or uncertain to a person.
- Classify, retrieve, route, draft, validate (7 checks), with a decision log and a kill switch
- 95.8% out-of-fold intent accuracy and 96.2% top-5 retrieval hit rate on the project dataset
- No unsupported claims in 60 human-reviewed replies (one reviewer, development tickets)
- `Python` `FastAPI` `OpenRouter` `sentence-transformers`

### 🏥 [Sahyog Care Companion](https://github.com/hemanth10-bit/sahyogcare): agentic patient and clinic platform
Doctor finding and booking, cited Q&A over medical reports, and a doctor scribe where nothing is final until signed.
- 10 safety invariants: red-flag rules run before any model, and patient isolation is enforced in the database
- Golden eval sets of 30, 16 and 46 cases written before the code, plus 21 architecture decision records
- Simulated FDE brief: fictional client, synthetic or public data, not clinically validated
- `Python` `LangGraph` `FastAPI` `Postgres` `pgvector` `Supabase`

## Background
- **Technical Lead, Infrastructure & Incident Engineering, Verint** (2022 to present): priority-based triage that improved SLA efficiency 30% and cut MTTR 20%; Azure endpoint security across 100+ production nodes
- **Platform Engineering, LTIMindtree** (2018 to 2022): ServiceNow ITSM for 500+ users; automated assignment rules that cut ticket routing time 40%

## Certifications
Advanced FDE (FDE Academy × IIT Roorkee) · Azure Administrator · ServiceNow CSA

## Stack
Python · TypeScript · SQL · FastAPI · Node.js · React · LangChain · LangGraph · Postgres/pgvector · Supabase · Gemini · Groq · Azure AI Foundry · Docker · Vercel

📫 [LinkedIn](https://www.linkedin.com/in/hemanth-kumar-p-485ba2162/)
