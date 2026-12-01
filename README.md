# Gabriel Alves

Software Engineer. I build fullstack products with TypeScript, Next.js, Node.js and PostgreSQL, and I ship LLM agents with tool calling and evals.

I currently work as a Software Engineer at GemHaus.

Computer Science degree from FAESA (2021 to 2024).

## What I work with

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat" />
  <img alt="Zod" src="https://img.shields.io/badge/Zod-structured%20outputs-3068B7?style=flat" />
  <img alt="Langfuse" src="https://img.shields.io/badge/Langfuse-evals%20and%20tracing-000000?style=flat" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img alt="MCP" src="https://img.shields.io/badge/MCP-skill-555555?style=flat" />
  <img alt="RAG" src="https://img.shields.io/badge/RAG-skill-555555?style=flat" />
</p>

In production I have shipped a multi agent report pipeline in which the pipeline itself orchestrates. Deterministic steps fetch and scrape data in parallel. Small tool using agents then extract listing signals, check API data against listings, and band comps. Valuation stays deterministic. I have also built a LangGraph agent with human in the loop, where the team reviews a campaign draft before it is sent. Structured outputs are validated with Zod. I evaluate agents offline and in production with Langfuse (tracing and evals).

Python, MCP and RAG are part of my stack as skills I am still deepening. I have not shipped production RAG yet.

```mermaid
flowchart LR
  request[User request] --> pipeline[Deterministic pipeline]
  pipeline --> fetch[Parallel fetches and scrapes]
  fetch --> agents[Scoped tool using agents]
  agents --> signals[Listing signals]
  agents --> check[API versus listing check]
  agents --> band[Comp banding]
  signals --> result[Deterministic valuation]
  check --> result
  band --> result
  result --> langfuse[Langfuse tracing and evals]
```

## Projects

**Weather Agent**
A LangGraph agent with a Next.js chat UI. The model decides when to call a weather tool and the backend streams each step to the browser over SSE. There is a video walkthrough in the repo. This is a scoped exercise (stub weather tool, no live deploy).
https://github.com/SouzaGabriel26/weather-agent

**Decentralized Student ID**
A Next.js app for student ID cards issued on Ethereum.
Live: https://student-identification.vercel.app

I also contributed to team repos, including ZKSettle (Solana compliance, https://github.com/yuribodo/zksettle) and Proof of Learn (AI study roadmaps, https://github.com/yuribodo/proof-of-learn).

## Contact
LinkedIn: https://www.linkedin.com/in/souzagabriel26/
Email: gbsouzadeveloper@gmail.com
