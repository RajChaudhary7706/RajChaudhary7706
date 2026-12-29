<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Raj Chaudhary. I build AI agents and the backends that keep them reliable." width="100%">
</picture>

I'm a third-year B.Tech student in Electronics and Communication at IIIT Naya Raipur (2024–2028, CGPA 8.42/10). Most of my work is LLM agents, RAG, and the queues, databases and APIs behind them.

**[LinkedIn](https://linkedin.com/in/raj-chaudhary63)** · **[Email](mailto:rajchaudhary6390@gmail.com)** · **[All repositories](https://github.com/RajChaudhary7706?tab=repositories)**

## Highlights

- **Top 3 at the SEWA SETU Hackathon**, with an AI platform for government services that verifies documents, spots mismatches and helps citizens.
- **400+ data structures and algorithms problems solved** across LeetCode, GeeksforGeeks and CodeChef.

## Featured projects

### [CallPilot AI](https://github.com/RajChaudhary7706/CallPilot-AI)

**A phone receptionist that speaks Hindi, English and Hinglish, and books real appointments.**

- The model picks the tool; the server decides what is allowed. Nothing is booked, moved or cancelled until the caller says yes.
- Overlapping bookings are rejected inside a database transaction, so two callers can't take the same slot. An automated test checks this with two bookings at once.
- If the model fails twice, the caller is transferred to a person or gets a callback.

`TypeScript` `Fastify` `Twilio` `Gemini` `MySQL` `Prisma`

### [MultiAgentX](https://github.com/RajChaudhary7706/MultiAgentX)

**One chat for text, PDFs and images, routed to eight specialised agents.**

- Clear requests, such as coding questions and uploaded files, are routed by simple rules. An LLM decides the rest.
- The API gateway checks each session in Redis and passes the user's ID on, so the services behind it don't log users in again.
- Recent messages are cached in Redis for 24 hours, with MongoDB as the permanent store.

`Node.js` `Express` `LangGraph` `React` `MongoDB` `Redis` `Pinecone` `Firebase`

### [Distributed job queue](https://github.com/RajChaudhary7706/Distributed_Asynchronous_Task_Scheduler_and_Job_Queue_Engine)

**A background job engine designed to recover from crashed workers and dropped connections.**

- Every job is saved to PostgreSQL before it is queued, and a sweeper re-queues any that never reached Redis.
- Failed jobs retry with exponential backoff and jitter, then move to a dead-letter queue that can be replayed.
- Every change in a job's state is checked and written to an audit log. The sample PDF, email and video jobs are simulated.

`TypeScript` `BullMQ` `Redis` `PostgreSQL` `Docker`

### [QueryCrawler](https://github.com/RajChaudhary7706/QueryCrawler)

**Paste a website link, then ask questions about what's on it.** [Try the live demo](https://vector-crawl-engine-6ilz.vercel.app/) (the server can take about 30 seconds to wake up).

- A breadth-first crawler collects and cleans the pages, and answers are drawn from the passages it finds.
- Each session's data is kept in its own Pinecone namespace.

`Node.js` `React` `Pinecone` `Jina AI` `Gemini`

### [Video & Meeting Assistant](https://github.com/RajChaudhary7706/Video_Assistant_Agent)

**Turns a recording or YouTube link into a summary you can ask questions about.**

- English is transcribed on your own machine with Whisper; Hinglish goes through Sarvam AI.
- It pulls out decisions, open questions, and action items with owners and deadlines.
- The transcript is indexed in ChromaDB, so you can ask about anything that was said.

`Python` `LangChain` `Whisper` `Sarvam AI` `Mistral AI` `ChromaDB` `Streamlit`

## Tools I use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Cpython%2Ccpp%2Cnodejs%2Cexpress%2Cfastapi%2Creact%2Cnextjs%2Ctailwind%2Chtml%2Ccss%2Credis%2Cpostgres%2Cmysql%2Cmongodb%2Cprisma%2Cfirebase%2Cdocker%2Cgit&theme=dark&perline=10">
  <img src="https://skillicons.dev/icons?i=ts%2Cjs%2Cpython%2Ccpp%2Cnodejs%2Cexpress%2Cfastapi%2Creact%2Cnextjs%2Ctailwind%2Chtml%2Ccss%2Credis%2Cpostgres%2Cmysql%2Cmongodb%2Cprisma%2Cfirebase%2Cdocker%2Cgit&theme=light&perline=10" alt="TypeScript, JavaScript, Python, C++, Node.js, Express, FastAPI, React, Next.js, Tailwind CSS, HTML, CSS, Redis, PostgreSQL, MySQL, MongoDB, Prisma, Firebase, Docker and Git">
</picture>

**For AI work:** LangGraph, LangChain, Hugging Face, Gemini, OpenAI, Mistral AI, Pinecone, ChromaDB, Whisper

**Learning now:** Model Context Protocol, distributed systems, and AI on embedded hardware

## Get in touch

I'm open to collaborating on AI, backend and open-source projects. [Email me](mailto:rajchaudhary6390@gmail.com) or message me on [LinkedIn](https://linkedin.com/in/raj-chaudhary63).
