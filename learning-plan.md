# Claude AI Learning Plan

A structured learning path for Claude AI concepts, ordered from foundational to advanced.

---

## Roadmap

```mermaid
flowchart TD
    subgraph PrePhase["🎓 Pre-Phase: AI Fluency (Optional Foundation)"]
        P1[🎓 AI Fluency: Framework & Foundations]
        P2[🎓 AI Fluency for Students]
        P3[🎓 AI Fluency for Educators]
        P4[🎓 Teaching AI Fluency]
    end

    subgraph Phase1["🏗️ Phase 1: Foundations"]
        A[🤖 1 - Claude 4 Models] --> B[✍️ 2 - Prompt Engineering]
        B --> C[🔌 3 - API/SDKs]
    end

    subgraph Phase2["⚙️ Phase 2: Core Capabilities"]
        D[👁️ 4 - Vision]
        E[🔧 5 - Tool Use]
        F[🧠 6 - Extended Thinking]
    end

    subgraph Phase3["⚡ Phase 3: Optimization"]
        G[💾 7 - Prompt Caching]
        H[📊 8 - Evaluations]
    end

    subgraph Phase4["🧩 Phase 4: Advanced Patterns"]
        I[🔍 9 - RAG]
        J[🔗 10 - MCP]
    end

    subgraph Phase5["🤖 Phase 5: Agents & Automation"]
        K[🦾 11 - Agents]
        L[🖥️ 12 - Computer Use]
        M[💻 13 - Claude Code]
        N[⭐ 14 - Skills]
    end

    subgraph Phase6["🛠️ Phase 6: Practical Application"]
        O[🚀 15 - Hackathon Guide]
    end

    P1 & P2 & P3 & P4 -.->|Optional| A
    C --> D & E & F
    D & E & F --> G & H
    G & H --> I & J
    E --> K
    J --> K
    K --> L & M
    M --> N
    I & J & K & L & M & N --> O
```

---

## Timeline

| #   | Topic              | Estimated Time |
| --- | ------------------ | -------------- |
| 1   | Claude 4 Models    | 2-3 hours      |
| 2   | Prompt Engineering | 6-8 hours      |
| 3   | API/SDKs           | 4-6 hours      |
| 4   | Vision             | 2-3 hours      |
| 5   | Tool Use           | 4-6 hours      |
| 6   | Extended Thinking  | 2-3 hours      |
| 7   | Prompt Caching     | 2-3 hours      |
| 8   | Evaluations        | 3-4 hours      |
| 9   | RAG                | 6-8 hours      |
| 10  | MCP                | 4-6 hours      |
| 11  | Agents             | 8-10 hours     |
| 12  | Computer Use       | 4-6 hours      |
| 13  | Claude Code        | 4-6 hours      |
| 14  | Skills             | 2-3 hours      |
| 15  | Hackathon Guide    | 2-3 hours      |

**Total: ~55-80 hours**

---

## 🎓 Pre-Phase: AI Fluency (Optional Foundation)

For those new to AI or teaching AI concepts, these foundational courses provide essential context:

**Anthropic Official Courses (Skilljar):**
- [ ] 🎓 [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/)
- [ ] 🎓 [AI Fluency for Students](https://anthropic.skilljar.com/)
- [ ] 🎓 [AI Fluency for Educators](https://anthropic.skilljar.com/)
- [ ] 🎓 [Teaching AI Fluency](https://anthropic.skilljar.com/)

---

## 🏗️ Phase 1: Foundations

### 1. Claude 4 Models
Understanding the model family, capabilities, and differences between Haiku, Sonnet, and Opus variants.

**Resources:**
- [x] 📄 [Models Overview - Claude Docs](https://docs.claude.com/en/docs/about-claude/models/overview)
- [ ] 🔄️ [Claude 3 Model Card (PDF)](https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/Model_Card_Claude_3.pdf)
- [ ] 📄 [Introducing Claude 3.5 Sonnet](https://www.anthropic.com/news/claude-3-5-sonnet)
- [x] 🎥 [Claude Models Complete Guide - CodeGPT](https://www.codegpt.co/blog/anthropic-claude-models-complete-guide)

### 2. Prompt Engineering
Core skill for effectively communicating with Claude. Learn techniques for clear instructions, few-shot examples, and structured outputs.

**Resources:**
- [ ] 📄 [Prompt Engineering Overview - Claude Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [ ] 📄 [Claude 4 Best Practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices)
- [ ] 🎥 [Interactive Prompt Tutorial - GitHub](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [ ] 📄 [AWS Prompt Engineering Guide](https://aws.amazon.com/blogs/machine-learning/prompt-engineering-techniques-and-best-practices-learn-by-doing-with-anthropics-claude-3-on-amazon-bedrock/)

### 3. API/SDKs
How to programmatically interact with Claude. Essential for building any application.

**Anthropic Official Courses (Skilljar):**
- [ ] 🎓 [Building with the Claude API](https://anthropic.skilljar.com/)
- [ ] 🎓 [Claude with Amazon Bedrock](https://anthropic.skilljar.com/)
- [ ] 🎓 [Claude with Google Cloud's Vertex AI](https://anthropic.skilljar.com/)

**Resources:**
- [ ] 📄 [Get Started - Claude Docs](https://docs.claude.com/en/docs/get-started)
- [ ] 📄 [Anthropic Academy - Build with Claude](https://www.anthropic.com/learn/build-with-claude)
- [ ] 📄 [DataCamp - Getting Started with Claude 3 API](https://www.datacamp.com/tutorial/getting-started-with-claude-3-and-the-claude-3-api)
- [ ] 🎥 [Beginner's Tutorial for Claude API - Tilburg.ai](https://tilburg.ai/2025/01/beginners-tutorial-for-the-claude-api-python/)

---

## ⚙️ Phase 2: Core Capabilities

### 4. Vision
Understanding Claude's multimodal capabilities for image analysis and processing.

**Resources:**
- [ ] 📄 [Vision - Claude Docs](https://docs.claude.com/en/docs/build-with-claude/vision)
- [ ] 📄 [Best Practices for Vision - Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook/blob/main/multimodal/best_practices_for_vision.ipynb)
- [ ] 📄 [Roboflow - Claude 3 Opus Vision API](https://blog.roboflow.com/claude-3-opus-multimodal/)
- [ ] 🎥 [AWS Image Description App Guide](https://aws.amazon.com/blogs/machine-learning/build-a-generative-ai-image-description-application-with-anthropics-claude-3-5-sonnet-on-amazon-bedrock-and-aws-cdk/)

### 5. Tool Use
How Claude can call external functions and tools. Foundation for building agents.

**Resources:**
- [ ] 📄 [Tool Use - Claude Docs](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [ ] 📄 [MLQ.ai - Function Calling with Claude 3](https://blog.mlq.ai/claude-function-calling-tools/)
- [ ] 📄 [Composio - Claude Function Calling](https://composio.dev/blog/claude-function-calling-tools)
- [ ] 🎥 [Claude 3 Function Calling - YouTube](https://www.youtube.com/watch?v=fDErWDOT4XE)
- [ ] 📄 [GitHub Examples](https://github.com/hilmanski/claude-ai-function-calling-python)

### 6. Extended Thinking
Leveraging Claude's ability to reason through complex problems step-by-step.

**Resources:**
- [ ] 📄 [Extended Thinking Tips - Claude Docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/extended-thinking-tips)
- [ ] 📄 [Claude's Extended Thinking - Anthropic](https://www.anthropic.com/news/visible-extended-thinking)
- [ ] 📄 [Using Extended Thinking - Help Center](https://support.claude.com/en/articles/10574485-using-extended-thinking)
- [ ] 🎥 [Enable Extended Thinking - Class Central](https://www.classcentral.com/course/youtube-you-re-using-claude-wrong-here-s-how-to-make-it-actually-think-490256)
- [ ] 📄 [Deep Reasoning Guide](https://developertoolkit.ai/en/claude-code/quick-start/deep-reasoning/)

---

## ⚡ Phase 3: Optimization

### 7. Prompt Caching
Reduce latency and costs by caching repeated context in conversations.

**Resources:**
- [ ] 📄 [Prompt Caching - Claude Docs](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
- [ ] 📄 [Prompt Caching Announcement](https://www.anthropic.com/news/prompt-caching)
- [ ] 📄 [Anthropic Cookbook - Prompt Caching](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/prompt_caching.ipynb)
- [ ] 🎥 [Practical Guide - Medium](https://medium.com/@mcraddock/unlocking-efficiency-a-practical-guide-to-claude-prompt-caching-3185805c0eef)

### 8. Evaluations
Measuring and improving Claude's performance for your specific use cases.

**Resources:**
- [ ] 📄 [Evaluation Tool - Claude Docs](https://docs.claude.com/en/docs/test-and-evaluate/eval-tool)
- [ ] 📄 [Create Strong Evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- [ ] 📄 [Simon Willison - Building Evals](https://simonwillison.net/2024/Jun/18/claude-evals/)
- [ ] 🎥 [Eval-Driven Development - Fireworks](https://fireworks.ai/blog/eval-driven-development-with-claude-code)

---

## 🧩 Phase 4: Advanced Patterns

### 9. Retrieval Augmented Generation (RAG)
Combining Claude with external knowledge bases for more accurate, up-to-date responses.

**Resources:**
- [ ] 📄 [Contextual Retrieval - Anthropic](https://www.anthropic.com/news/contextual-retrieval)
- [ ] 📄 [Contextual Embeddings - Cookbook](https://github.com/anthropics/anthropic-cookbook/tree/main/skills/contextual-embeddings)
- [ ] 📄 [RAG with Pinecone - Cookbook](https://github.com/anthropics/anthropic-cookbook/blob/main/third_party/Pinecone/rag_using_pinecone.ipynb)
- [ ] 📄 [DataCamp - Contextual Retrieval](https://www.datacamp.com/tutorial/contextual-retrieval-anthropic)
- [ ] 🎥 [Together.ai - Implement Contextual RAG](https://docs.together.ai/docs/how-to-implement-contextual-rag-from-anthropic)

### 10. Model Context Protocol (MCP)
Standardized protocol for connecting Claude to external data sources and tools.

**Anthropic Official Courses (Skilljar):**
- [ ] 🎓 [Introduction to Model Context Protocol](https://anthropic.skilljar.com/)
- [ ] 🎓 [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/)

**Resources:**
- [ ] 📄 [MCP - Claude Docs](https://docs.claude.com/en/docs/mcp)
- [ ] 📄 [Introducing MCP - Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [ ] 📄 [MCP Quickstart](https://modelcontextprotocol.io/quickstart)
- [ ] 📄 [MCP Servers - GitHub](https://github.com/modelcontextprotocol/servers)
- [ ] 🎥 [Ultimate MCP Marathon - Class Central](https://www.classcentral.com/course/youtube-the-ultimate-mcp-marathon-in-one-sitting-464280)
- [ ] 📄 [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/en/unit0/introduction)

---

## 🤖 Phase 5: Agents & Automation

### 11. Agents
Building autonomous systems that can plan, reason, and execute multi-step tasks.

**Resources:**
- [ ] 📄 [Building Effective Agents - Anthropic](https://www.anthropic.com/research/building-effective-agents)
- [ ] 📄 [Claude Agent SDK - Anthropic](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [ ] 📄 [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [ ] 📄 [DataCamp - Claude Agent SDK Tutorial](https://www.datacamp.com/tutorial/how-to-use-claude-agent-sdk)
- [ ] 🎥 [Agentic AI DevOps Tutorial - Collabnix](https://collabnix.com/agentic-ai-development-with-claude-a-practical-devops-tutorial/)

### 12. Computer Use
Enabling Claude to interact with desktop applications and web browsers.

**Resources:**
- [ ] 📄 [Computer Use Tool - Claude Docs](https://docs.claude.com/en/docs/agents-and-tools/tool-use/computer-use-tool)
- [ ] 📄 [DataCamp - Anthropic Computer Use](https://www.datacamp.com/blog/what-is-anthropic-computer-use)
- [ ] 📄 [Step-by-Step Tutorial - Research Graph](https://hub.researchgraph.org/how-to-use-claude-to-control-your-computer-a-step-by-step-computer-use-tutorial/)
- [ ] 🎥 [Skywork - Automation Guide](https://skywork.ai/blog/how-to-use-claude-computer-use-automation-guide/)

### 13. Claude Code
Anthropic's CLI agent for software engineering tasks.

**Anthropic Official Courses (Skilljar):**
- [ ] 🎓 [Claude Code in Action](https://anthropic.skilljar.com/)

**Resources:**
- [ ] 📄 [CLI Reference - Claude Docs](https://docs.claude.com/en/docs/claude-code/cli-reference)
- [ ] 📄 [Claude Code - Anthropic](https://www.anthropic.com/claude-code)
- [ ] 📄 [DataCamp - Claude Code Guide](https://www.datacamp.com/tutorial/claude-code)
- [ ] 📄 [Shipyard - CLI Cheatsheet](https://shipyard.build/blog/claude-code-cheat-sheet/)
- [ ] 🎥 [AI Engineer Guide - Prompts & Tool Definitions](https://aiengineerguide.com/blog/claude-code-prompt/)

### 14. Skills
Extending Claude Code with custom capabilities and workflows.

**Resources:**
- [ ] 📄 [Claude Skills Announcement](https://www.anthropic.com/news/skills)
- [ ] 📄 [Intro to Claude - Skills](https://docs.anthropic.com/en/docs/intro-to-claude)
- [ ] 📄 [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)
- [ ] 🎥 [Build with Claude - Anthropic Academy](https://www.anthropic.com/learn/build-with-claude)

---

## 🛠️ Phase 6: Practical Application

### 15. Hackathon Hacker Guide
Putting it all together - practical tips for building with Claude quickly.

**Resources:**
- [ ] 📄 [Anthropic Academy - Hackathon Guide](https://www.anthropic.com/learn/build-with-claude)
- [ ] 📄 [Anthropic Quickstarts - GitHub](https://github.com/anthropics/anthropic-quickstarts)
- [ ] 📄 [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)
- [ ] 🎥 [Forum x Anthropic Hackathon Resources](https://www.forumvc.com/forum-ventures-x-anthropic-ai-hackathon)

---

## Rationale

This order ensures:
- [ ] **Prerequisites are learned first** (e.g., Tool Use before Agents)
- [ ] **Core concepts before optimizations** (understand basics before caching)
- [ ] **Individual capabilities before composite systems** (tools → MCP → agents)
- [ ] **Theory before practice** (all concepts before hackathon guide)

## Igor's Notes

### Models

| Claude Sonnet 4.5                            | Claude Haiku 4.5                              | Claude Opus 4.1                                   |
| -------------------------------------------- | --------------------------------------------- | ------------------------------------------------- |
| smartest model for complex agents and coding | fastest model with near-frontier intelligence | Exceptional model for specialized reasoning tasks |


