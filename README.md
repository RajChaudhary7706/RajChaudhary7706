<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Raj Chaudhary. I build AI agents and the backends that keep them reliable." width="100%">
</picture>

I'm a third-year B.Tech student in Electronics and Communication at IIIT Naya Raipur (2024–2028). Most of my work is LLM agents, RAG, and the queues, databases and APIs behind them.

**[LinkedIn](https://linkedin.com/in/raj-chaudhary63)** · **[Email](mailto:rajchaudhary6390@gmail.com)** · **[All repositories](https://github.com/RajChaudhary7706?tab=repositories)**

## Featured projects

### [CallPilot AI](https://github.com/RajChaudhary7706/CallPilot-AI)

**A phone receptionist that speaks Hindi, English and Hinglish, and books real appointments.**

- The model picks the tool; the server decides what is allowed. Nothing is booked, moved or cancelled until the caller says yes.
- Overlapping bookings are rejected inside a database transaction, so two callers can't take the same slot.
- If the model fails twice, the caller is transferred to a person or gets a callback.

`TypeScript` `Fastify` `Twilio` `Gemini` `MySQL` `Prisma`

### [MultiAgentX](https://github.com/RajChaudhary7706/MultiAgentX)

**One chat for text, PDFs and images, routed to eight specialised agents.**

- A LangGraph router chooses between chat, coding, search, vision, image analysis, PDF, PDF question-answering and slides.
- Auth, chat, agent and billing run as separate services behind one API gateway, with sessions kept in Redis.

`Node.js` `Express` `LangGraph` `React` `MongoDB` `Redis` `Pinecone`

### [Distributed job queue](https://github.com/RajChaudhary7706/Distributed_Asynchronous_Task_Scheduler_and_Job_Queue_Engine)

**A background job engine designed to recover from crashed workers and dropped connections.**

- Every job is saved to PostgreSQL before it is queued, and a sweeper re-queues any that never reached Redis.
- Failed jobs retry with exponential backoff and jitter, then move to a dead-letter queue that can be replayed.

`TypeScript` `BullMQ` `Redis` `PostgreSQL` `Docker`

### [QueryCrawler](https://github.com/RajChaudhary7706/QueryCrawler)

**Paste a website link, then ask questions about what's on it.** [Try the live demo](https://vector-crawl-engine-6ilz.vercel.app/) (the server can take about 30 seconds to wake up).

- A custom crawler collects the pages, and answers are drawn from the passages it finds.
- Each session's data is kept in its own Pinecone namespace.

`Node.js` `React` `Pinecone` `Jina AI` `Gemini`

### [Video & Meeting Assistant](https://github.com/RajChaudhary7706/Video_Assistant_Agent)

**Turns a recording or YouTube link into a summary you can ask questions about.**

- English is transcribed on your own machine with Whisper; Hinglish goes through Sarvam AI.
- It pulls out decisions, open questions, and action items with owners and deadlines.

`Python` `LangChain` `Whisper` `Sarvam AI` `Mistral AI` `ChromaDB` `Streamlit`

## Tools I use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,python,cpp,nodejs,express,fastapi,react,nextjs,redis,postgres,mysql,mongodb,prisma,docker,git&theme=dark&perline=8">
  <img src="https://skillicons.dev/icons?i=ts,js,python,cpp,nodejs,express,fastapi,react,nextjs,redis,postgres,mysql,mongodb,prisma,docker,git&theme=light&perline=8" alt="TypeScript, JavaScript, Python, C++, Node.js, Express, FastAPI, React, Next.js, Redis, PostgreSQL, MySQL, MongoDB, Prisma, Docker and Git">
</picture>

**For AI work:** LangGraph, LangChain, Gemini, OpenAI, Mistral AI, Pinecone, ChromaDB, Whisper

**Learning now:** Model Context Protocol, distributed systems, and AI on embedded hardware

## Get in touch

I'm open to collaborating on AI, backend and open-source projects. [Email me](mailto:rajchaudhary6390@gmail.com) or message me on [LinkedIn](https://linkedin.com/in/raj-chaudhary63).
