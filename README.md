<div align="center">

# Hi, I'm Preksha 👋

### AI Engineer · I build AI products people can trust

**AI suggests, code decides.** I like the part after the demo: talking to users, adding guardrails, and shipping something that works.

MS in Artificial Intelligence @ Northeastern University (Seattle) · Looking for **AI Engineer / ML Engineer / Forward Deployed Engineer** roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prekshadewoolkar/)
[![X](https://img.shields.io/badge/X-000000?logo=x&logoColor=white)](https://x.com/prekshaaa2166)
[![Medium](https://img.shields.io/badge/Medium-000000?logo=medium&logoColor=white)](https://medium.com/@officialpreksha2166)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/prekshad2166)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-success)](https://preksha2166.github.io)

</div>

---

## 🧭 How I build

- **Code decides, AI explains.** In VisaShield, trained models give the verdict and the LLM only explains it. In SignalSift, code checks every quote the LLM pulls against the transcript.
- **People approve what matters.** Kharcha pays only inside limits you approved. In TAlly, no grade counts until the TA approves it. SignalSift hands every conclusion back to the founder.
- **Private by default.** TAlly grades on the TA's own laptop. SignalSift swaps names and emails for pseudonyms in the browser before anything leaves it. hybrid-rag-eval strips personal data before indexing and checks permissions before it ranks anything.
- **Ship it and measure it.** Live demos people can try, and offline evaluation before I trust a model's numbers. In hybrid-rag-eval, a CI check blocks any change that makes search worse.

---

## 🚀 What I've shipped

Each project starts with a real user and a real problem. Most have a live demo you can try.

| Project | What it does | Built with |
|---|---|---|
| 🩺 **[flake-doctor](https://github.com/ChiragPatankar/flake-doctor)** · [PyPI](https://pypi.org/project/flake-doctor/) <br> [![PyPI downloads](https://static.pepy.tech/badge/flake-doctor)](https://pepy.tech/project/flake-doctor) | Open-source developer tool that finds flaky pytest tests in your GitHub Actions history, shows what they cost, and helps prove the cause and the fix. Published on PyPI and the GitHub Marketplace. <sub>Built with [Chirag Patankar](https://github.com/ChiragPatankar)</sub> | Python · pytest · GitHub Actions |
| 📚 **[hybrid-rag-eval](https://github.com/preksha2166/hybrid-rag-eval)** | Search-and-answer system for company documents that **proves its quality with numbers**. Combines keyword search and embeddings, reranks the results, and scores every change on 95 labeled questions; a CI check blocks changes that hurt quality, speed or permissions. Filters by who can see what **before** ranking, strips personal data, and serves an API and an MCP server for agents. Key finding: the same reranker hurt on a public benchmark but was the biggest win on company docs, so test on the customer's own data. <sub>Built for forward-deployed pilots: one config per customer, a debug UI and a customer-facing pilot report</sub> | Python · BM25 + embeddings · reranking · FastAPI · MCP |
| 🔎 **[SignalSift](https://github.com/preksha2166/signalsift)** · [demo](https://signalsift.onrender.com) · [video](https://youtu.be/-vCXaGkDfvM) | Agent that turns founders' customer interviews into evidence you can check. Every quote is verified against the transcript, themes come with the quotes that **contradict** them, and the founder makes the final call. <sub>Built with [Chirag Patankar](https://github.com/ChiragPatankar) · started at HETIC AI Agents for Founders 2026</sub> | Python · FastAPI · gpt-oss (open-weight LLM) |
| 💸 **[Kharcha](https://github.com/preksha2166/kharcha)** · [demo](https://kharcha-eka5.onrender.com) · [video](https://youtu.be/27xjjOc04qQ) | AI money copilot for international students. Reads your lease and fee notices, plans around when money from home lands, and pays through PayPal, but **only inside limits you approved**. Anything outside the limit is blocked. <sub>Built with [Chirag Patankar](https://github.com/ChiragPatankar) · started at the PayPal AI Hackathon 2026</sub> | Python · Gemini · PayPal APIs |
| 🛡️ **[VisaShield](https://github.com/preksha2166/visashield)** · [demo](https://visashield.onrender.com) · [video](https://www.youtube.com/watch?v=wrhIIj5YOkQ) | Checks a suspicious call, text or job offer for scams that target international students (fake ICE/USCIS calls, fake OPT employers). Trained models give the verdict; the LLM only explains it. Works in the student's language and over email. <sub>Started at ForgeHacks 2026 (AI + Cybersecurity)</sub> | Python · DistilBERT · LLMs |
| ✅ **[TAlly](https://github.com/preksha2166/tally)** | Private grading copilot for TAs. Runs Gemini Nano **on the TA's laptop**, explains every lost point, and drafts personal feedback. The cloud only sees anonymized class-wide patterns. <sub>Started at #BuildHybridAI 2026</sub> | TypeScript · Firebase AI Logic · Gemini Nano |
| 📊 **[Engagement vs Learning](https://github.com/preksha2166/Engagement-vs-Learning)** · [paper](https://preksha2166.github.io/Engagement-vs-Learning/paper.html) · [demo](https://preksha2166.github.io/Engagement-vs-Learning/) | **ML research.** Rebuilt a patent-pending hybrid tutor recommender (SVD + TF-IDF + engagement ranking + K-Means) and audited it offline on 22k EdNet learners and OULAD with doubly-robust off-policy evaluation. Policies tuned for learning raise immediate learning by about 4 points, but only about 0.5 points survive to the next day. | Python · knowledge tracing (GRU) · off-policy evaluation |
| 📄 **[Research Paper Fetcher MCP](https://github.com/preksha2166/Research_Paper_Fetcher_MCP)** · [live](https://research-paper-fetcher-mcp.officialpreksha2166.workers.dev/) | MCP server that lets LLMs search and fetch academic papers. | TypeScript · MCP |
| 🌊 **[TRUSTLINE: ABYSS](https://github.com/preksha2166/Defense-tech-jam)** | Browser game about **calibrated trust in an imperfect AI teammate**: the score tracks whether you rely on the AI only when the evidence supports it. <sub>Defense Tech Jam Seattle 2026, team of 4. My part: UI/UX and frontend, the AI teammate's recommendations and dialogue, scenario content, video and docs.</sub> | JavaScript |
| 💀 **[Deadline Reaper](https://github.com/preksha2166/Deadline-Reaper)** · [demo](https://deadline-reaper.vercel.app) | Grade-rescue planner: tells you what you still need on remaining work, whether your target is possible, and where extra effort pays off most. All math is deterministic, no AI guesses. <sub>Started at Kiroween 2026</sub> | TypeScript · Kiro |

<details>
<summary><b>Earlier projects</b></summary>

- 📑 [AI Resume Relevance Analyzer](https://github.com/preksha2166/AI-Resume-Relevance-Analyzer) · [demo](https://ai-resume-analyzer-and-relevance-system.streamlit.app/): resume screening with NLP and semantic similarity
- 💬 [StackIt](https://github.com/preksha2166/StackIt-AI-QA-Platform): full-stack Q&A platform with semantic search, duplicate detection and moderation
- ☠️ [AI Toxic Comment Moderator](https://github.com/preksha2166/AI-Toxic-Comment-Moderator): multi-label toxicity classification with moderation workflows
- 🔩 [AI Weld Defect Classifier](https://github.com/preksha2166/AI-Weld-Defect-Classifier): CNN-based weld defect detection
- 📈 [Crypto Sentiment Analysis](https://github.com/preksha2166/Crypto-Sentiment-Analysis) · [demo](https://huggingface.co/spaces/preksha2166/Sentiment_Analysis_in_Cryptocurrency_Trading): sentiment signals for crypto trading

</details>

---

## 🛠 Tech I use

- **Languages:** Python · TypeScript · JavaScript · Java · SQL
- **AI / ML:** PyTorch · TensorFlow · scikit-learn
- **LLM engineering:** LangChain · RAG (FAISS, vector DBs, hybrid search, reranking) · retrieval evaluation · MCP · AI agents · Gemini · OpenAI · Claude · on-device AI (Gemini Nano)
- **Web & backend:** FastAPI · React · Next.js · Node.js · Flask · Streamlit · Tailwind
- **Data & deployment:** MySQL · Render · GitHub Actions

---

## ✍️ Writing

I write about applied AI on [Medium](https://medium.com/@officialpreksha2166): RAG, MCP, small language models, and lessons from shipping AI apps.

---

<div align="center">

**Building AI that people can trust, one project at a time.** Say hi, I reply to every message.

</div>
