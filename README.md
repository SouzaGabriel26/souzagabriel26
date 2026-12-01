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

In production I have shipped a multi agent pipeline in which the pipeline itself orchestrates, and an agent with human in the loop review. Structured outputs are validated with Zod, and I evaluate agents offline and in production with Langfuse (tracing and evals). Python, MCP and RAG are also part of my stack.

## How I build agents

**Agent loop**

```mermaid
flowchart LR
  input[Input] --> model[Model]
  model -->|optional tool call| tool[Tool]
  tool -->|result always returns| model
  model --> output[Final answer]
  model -.-> trace[Tracing and evals]
```

The model decides whether to call a tool. Every tool result goes back to the model before it answers.

**Deterministic pipeline with small agents**

```mermaid
flowchart LR
  request[Request] --> steps[Deterministic steps in parallel]
  steps --> agents[Small scoped agents]
  agents --> result[Deterministic result]
  result -.-> trace[Tracing and evals]
```

The pipeline orchestrates, small agents handle scoped judgment, and the final result stays deterministic.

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
