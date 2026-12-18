<div align="center">

# 🤖 Ask Loki

**Embedded AI assistant for NetSuite with human-in-the-loop control**

<img src="https://img.shields.io/badge/NetSuite-SuiteScript%202.1-0F4C81?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM-Assistant-555555?style=flat-square"/>
<img src="https://img.shields.io/badge/RAG-Knowledge%20Base-555555?style=flat-square"/>
<img src="https://img.shields.io/badge/Human--in--the--loop-Approvals-2E7D32?style=flat-square"/>

</div>

## Overview

Ask Loki is a conversational AI assistant that lives directly inside NetSuite. It was delivered before Oracle released its own native AI assistant for NetSuite.

Users ask questions in plain language and get answers grounded in the company's own processes and live ERP data, without leaving the screen they are working on. When the assistant recommends a change, the change is recorded as a proposal and waits for a person to approve it before anything is written back to NetSuite.

## What It Does

- **Process knowledge:** answers "how do I" and troubleshooting questions from an internal knowledge base, which reduces IT escalations and makes process knowledge self-service
- **Data questions:** reads live NetSuite data to answer operational questions in plain language
- **Planning recommendations:** proposes planning and purchasing actions based on current demand, inventory and capacity
- **Human-in-the-loop approvals:** every proposed change is logged as pending and only applied after a person approves it

## How It Works

```mermaid
flowchart LR
  U[NetSuite user] --> CHAT[Ask Loki chat<br/>inside NetSuite]
  CHAT --> LLM[LLM]
  LLM --> KB[Knowledge base<br/>RAG]
  LLM --> DATA[Read-only NetSuite data<br/>SuiteQL]
  LLM --> PROP[Proposed action<br/>status: Pending]
  PROP --> HUMAN{Human review}
  HUMAN -- Approve --> NS[(Write back to NetSuite)]
  HUMAN -- Reject --> LOG[Audit log]
  NS --> LOG
```

## Design Principles

- **Human-in-the-loop by default:** the AI suggests, a person decides
- **Least privilege:** the assistant reads through a restricted role and cannot write to NetSuite directly
- **Grounded answers:** responses are based on approved company knowledge and live data, not general model knowledge
- **Full audit trail:** every question, proposal and approval is recorded

## Note

This repository is a portfolio write-up. The production code and data belong to a private NetSuite account and are not published.
