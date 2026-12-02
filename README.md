**Best with:** Python · LLM agents and tool calling · RAG (hybrid search, reranking, evals) · FastAPI · AWS (ECS, S3, SQS) · Docker
**Familiar with:** Django · React / TypeScript · PostgreSQL · MongoDB Atlas Search · PyTorch · LangGraph · Langfuse

> 💡 **TL;DR**: AI engineer with two years in industry and three years of ML research before that. I like building LLM systems end to end and actually shipping them: voice and language services for a European Commission project at Pangeanic (which I also deployed on AWS myself), and an AI agent for recruiters at Nova, where I also brought 24 new European countries into a search over 800M+ profiles. I don't trust a number I haven't measured, so benchmarks, evals and cost tracking go into everything I build. What I'm after: a team where people use what I build and I get to own it from start to finish.

---

## About Daniel

I got into AI out of pure curiosity: I wanted to understand how a computer could learn to do the things we do. I spent three years in a university research lab and published two papers, but I realised what I really wanted was to see people using my work, so I jumped to industry. These days I work with coding agents all day: I write less of the code and review more of it, and I keep my focus on what agents still get wrong, like long-term design and building what was actually meant.

### Main Achievements

- **Nova: agent accuracy from 89% to 97%.** A new ranking for location resolution pushed the recruiter agent from 89% to 97% on a labelled benchmark of 264 queries, and it shipped to production.
- **Nova: 24 new countries in the data pipeline.** I ingested and cleaned their profiles so the search could use them, in a database of 800M+ profiles. Along the way I added new tools to the agent and, because nobody had asked for it yet, a cache for LLM calls.
- **Pangeanic: voice and language services for a European Commission project.** Speech-to-text, text-to-speech, dubbing, subtitles and translation as microservices, containerised with Docker and deployed to production by me on AWS (ECR, Docker Compose). I met the client every week, and when they asked for building blocks instead of end-to-end flows, I split the API into atomic endpoints they could combine.
- **Pangeanic: human-in-the-loop review.** I designed and built the workflow that handed linguists an automatic transcript to fix instead of making them transcribe from scratch, which cut their review time in half.
- **Research: two papers at ICIAP**, including COVID prediction from chest X-rays. My final-degree project, detecting gravitational waves with neural networks, got honours.

### Most-Prideful Builds

#### 🎬 [Video RAG](https://github.com/dx0rr0/RAG-App) · [Try it live](https://video-rag-demo.onrender.com)

*Solo • Python, FastAPI, SQLite, OpenRouter, MCP*

[![Video RAG answering a question about a talk, with citations to the exact minute](https://raw.githubusercontent.com/dx0rr0/exponential/main/assets/video-rag.gif)](https://video-rag-demo.onrender.com)

Ask the AI Engineer talks anything. It turns any YouTube channel, podcast or recording into a library you can question: hybrid BM25 + BGE-M3 retrieval with RRF, answers that cite the exact minute, citation checks, a faithfulness check, and an honest "the talks don't cover that" when the evidence isn't there.

#### 📞 [Voice claims agent](https://github.com/dx0rr0/voice-claims-agent) · [Watch the demo](https://www.youtube.com/watch?v=l7fzFCCbyWM)

*Solo • Django Channels, Celery, Postgres, React + TypeScript*

[![Demo video of the voice claims agent](https://raw.githubusercontent.com/dx0rr0/exponential/main/assets/voice-agent.jpg)](https://www.youtube.com/watch?v=l7fzFCCbyWM)

A Spanish voice agent that takes a car-insurance claim over the phone. The LLM does the talking, but the code owns the flow and validates every field the model proposes, critical messages come from templates instead of the LLM, and seven eval scenarios run against an LLM playing the caller.

#### 🏋️ [IronLog](https://github.com/dx0rr0/IronLog) · [Open it](https://ironlog-henna-ten.vercel.app/)

*Solo • React, Vite, IndexedDB, PWA*

[![IronLog on a phone: home, a workout in progress and the progress charts](https://raw.githubusercontent.com/dx0rr0/exponential/main/assets/ironlog.png)](https://ironlog-henna-ten.vercel.app/)

The offline-first workout tracker I use every time I train (works best on your phone; the screenshots use sample data). I export my history as JSON and analyse my training with an LLM.

*More builds:* [kindle-drop](https://github.com/dx0rr0/kindle-drop) (send articles and PDFs to a Kindle over SFTP, with PDF→EPUB conversion), [TranslatEpub](https://github.com/dx0rr0/TranslatEpub) (translate books with LLMs: batching, caching, retries and cost tracking), a [Transformer from scratch](https://github.com/dx0rr0/Transformer-Implementation) in PyTorch, and [lora-int8-lab](https://github.com/dx0rr0/lora-int8-lab) (hand-written LoRA and int8 quantization, in progress).

### Experience (TL;DR)

- **AI Engineer, Nova**: *Jun 2026 – Sep 2026.* AI agent for recruiters: agent tools, location resolution, data pipeline. Python, LangGraph, MongoDB Atlas Search, Prefect, Langfuse.
- **AI Engineer, Pangeanic**: *Sep 2024 – Jun 2026.* Voice and language microservices for a European Commission project, plus human-in-the-loop review. Python, FastAPI, AWS (ECR, S3, SQS), Docker, Docker Compose.
- **ML Researcher, Universitat Politècnica de València (PRHLT)**: *2021 – 2024.* Computer vision and deep learning; two ICIAP papers.
- **Education**: BSc Computer Engineering, UPV (8.7/10, 7 distinctions). MSc in Artificial Intelligence, UPV: coursework completed (8.1/10), thesis not submitted.

---

## How I Work

- **Gets me pumped:** seeing people actually use what I built, owning a piece of the product from start to finish, and agents that do real work instead of looking good in a demo.
- **Disappoints me:** bad communication, and people being disrespectful to each other at work. A team where people explain themselves clearly and treat each other well matters more to me than almost anything else.
- **Strengths:** I measure before I claim anything, from a labelled benchmark at Nova to evals and cost tracking in my own projects. And I'll happily pick up work nobody asked for if it makes the product better, like that LLM-call cache.
- **Improvement points:** I move fast and like taking on a lot at once, so small details can slip through. That's exactly why I lean on tests and reviews to catch them.
- **Known behaviours / comms style:** I'm good at getting what the other person means. I get along easily with technical people and I adjust when the audience isn't technical, and when two people are talking past each other I'm often the one who gets both sides and helps them meet in the middle.

---

## Other

### Some personal stuff

- I train at the gym, and IronLog is the app I built for it.
- I read on a Kindle, which explains why two of my side projects are reading tools.
- I'm into Bitcoin and I'm learning how it works hands-on, running it locally.
- Languages: Spanish and Catalan (native), English (professional), French (elementary).

### My vision

In five years I want to have built the agent side of a product at a startup or scale-up, either designing it myself or as one of the people who did, with real responsibility for it and something cool to show for it. I'm looking for the team where that starts, in Spain or anywhere in Europe.
