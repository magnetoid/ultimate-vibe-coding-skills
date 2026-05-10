# The Ultimate Guide to Vibe Coding (2026 Edition)

"Vibe coding" (coined by Andrej Karpathy in early 2025) is a paradigm shift in software development. The developer's role transitions from writing code line-by-line to acting as an **architect, guide, and reviewer**, using natural language to steer Large Language Models (LLMs) towards the desired application state.

While it lowers the barrier to entry, vibe coding is a highly technical skill requiring disciplined engineering principles, context management, and rigorous review. 

This repository serves as a deep-dive analysis into the best practices of vibe coding and provides specific rule sets tailored for the leading LLMs on the market.

---

## Part 1: Universal Vibe Coding Best Practices & Skills

To move from "casual prompting" to production-ready development, every vibe coder must master these core disciplines:

### 1. Requirements Engineering & The "Architecture-First" Approach
Never start a session by asking the AI to "build an app." Vague prompts lead to over-engineered, unmaintainable, or hallucinated code.
*   **Draft a Spec (Plan Mode):** Start by creating a `docs/planning.md` or `spec.md` file. Define the product requirements, tech stack, data flow, and constraints before any code is generated.
*   **Establish a Source of Truth:** Use project-level instruction files (like `.cursorrules`, `AGENTS.md`, or `.windsurfrules`) to enforce conventions, architectural styles, and preferred libraries. This keeps the AI consistent across different sessions.

### 2. Context Curation ("Context is King")
An AI is only as smart as the exact context it holds in its current working memory.
*   **Avoid Context Rot:** Long conversation threads cause models to lose focus and hallucinate. Start fresh sessions frequently. Pass along a summarized `context.md` from the previous session to maintain continuity.
*   **Feed Granular Context:** Don't dump your entire codebase unless necessary. Use tools to target specific files, API docs, or database schemas relevant to the immediate task.

### 3. Atomic Task Chunking & Modularity
Break down your implementation into highly focused, testable increments.
*   **Keep it Small:** Maintain small, manageable file sizes (ideally under 400 lines). This keeps the AI focused and drastically improves code maintainability.
*   **Step-by-Step Generation:** Instead of "Build the authentication flow," prompt: "Create the login form UI in `Login.tsx` using the design system in `index.css`." Verify each chunk before proceeding.

### 4. Zero-Trust Verification & Test-Driven Development (TDD)
Treat the AI as an exceptionally fast, knowledgeable, but sometimes careless junior developer.
*   **Write Tests First:** Ask the AI to write unit tests for the intended logic *before* generating the implementation. When it generates code, verify it against those tests to catch hallucinations early.
*   **Human-in-the-Loop Review:** You must read and audit the generated code. Never merge AI-generated code without verification, especially regarding security (OWASP top 10) and performance.
*   **Interrupt Often:** If the AI starts to deviate or loop on a bad solution, interrupt the generation early and course-correct.

---

## Part 2: LLM-Specific Rulesets & Prompting Strategies

Different LLMs possess distinct "personalities," architectural strengths, and weaknesses. A master vibe coder utilizes a **Strategic Stack**, switching models based on the task at hand.

### 🤖 Claude (Anthropic)
**Role:** The Architect & Refactor Master
Claude (e.g., Claude 3.5/3.7 Sonnet) is widely considered the gold standard for complex logic, system architecture, and production-grade engineering. 

**Rules & Strategies for Claude:**
1.  **Use XML Tagging:** Claude parses structured prompts exceptionally well. Wrap your instructions in tags like `<context>`, `<code>`, and `<task>` to ensure perfect requirement adherence.
2.  **Assign Heavy Refactoring:** Use Claude for complex transformations. Example: *"Refactor this module to apply SOLID principles, abstract state management, and improve error handling."*
3.  **Enforce Strict Compliance:** Claude follows constraints rigidly. If you have a highly specific design system or custom framework, Claude is the least likely to hallucinate generic alternatives.
4.  **Mitigate Over-engineering:** Claude can sometimes build unnecessarily complex abstractions. Explicitly add: *"Keep the solution as simple as possible without unnecessary abstractions."*

### ⚡ GPT (OpenAI / ChatGPT)
**Role:** The Versatile Prototyper
GPT models (e.g., GPT-4o / GPT-o1/o3) excel at rapid ideation, zero-to-one prototyping, and solving isolated problems through iterative conversation.

**Rules & Strategies for GPT:**
1.  **Use Persona Prompting:** GPT responds exceptionally well to role-playing. Example: *"Act as a Senior Staff Engineer. Write a modern, high-performance API endpoint..."*
2.  **Iterate Rapidly on "Vibe":** Use GPT for the creative phase of UI generation. Ask it to generate multiple variations of a component to see what looks and feels best.
3.  **Combat Laziness (Truncation):** GPT has a known tendency to use placeholders in long outputs (e.g., `// ... rest of code`). Counter this by appending: *"CRITICAL: Provide the completely updated file. Do NOT truncate, omit code, or use placeholders."*
4.  **Verify Architectural Consistency:** GPT can occasionally introduce minor logical bugs when modifying multiple interdependent files. Use it for building isolated chunks, but verify the integration carefully.

### 🧠 Gemini (Google)
**Role:** The Deep Context Analyzer
Gemini's superpower is its massive context window (millions of tokens) and incredibly fast ingestion speed, allowing it to "read" entire environments.

**Rules & Strategies for Gemini:**
1.  **Repository-Wide Ingestion:** Upload an entire codebase and prompt: *"Map out the data flow from the frontend API call to the database layer and identify all potential security bottlenecks."*
2.  **Consume Full Documentation:** When working with a new or obscure library, paste the entire documentation PDF/site into Gemini and prompt: *"Based strictly on these docs, write a function that implements [Task]."*
3.  **Cross-File Bug Hunting:** Feed it comprehensive server logs alongside dozens of related files to trace the root cause of a silent or distributed bug.
4.  **Use as the "Brains", not the "Hands":** Gemini is phenomenal at analysis but can sometimes lack precise syntactical generation compared to Claude. Use Gemini to figure out *what* needs to be done, and pass that analysis to Claude to write the actual code.

### 🐋 DeepSeek
**Role:** The Efficient Reasoner / Open Source Champion
DeepSeek models (e.g., DeepSeek Coder, R1) offer exceptional algorithmic coding capabilities and reasoning traces, often rivaling frontier models at a fraction of the cost.

**Rules & Strategies for DeepSeek:**
1.  **Leverage Chain-of-Thought (CoT):** DeepSeek models (especially R1 variants) excel when allowed to "think." Use them for complex mathematical implementations, intricate algorithms, or optimization tasks where seeing the reasoning trace is valuable.
2.  **Test Generation:** DeepSeek is highly effective at edge-case detection. Prompt it to: *"Write an exhaustive suite of unit tests for this function, focusing on edge cases, null states, and performance limits."*
3.  **Local / Cost-Efficient Workflows:** Because of its efficiency, DeepSeek is ideal for running highly repetitive tasks (like bulk docstring generation or linting fixes) via API without racking up massive bills.
4.  **Watch for UI/UX Nuance:** While excellent at logic, DeepSeek may struggle slightly more with modern UI "vibes" (like Tailwind aesthetics or framer-motion animations) compared to GPT-4o or Claude.

---

## Conclusion: The Ideal Workflow

1.  **Planning:** Write a `spec.md` with **GPT-4o**.
2.  **Research:** Ingest docs and analyze existing architecture with **Gemini**.
3.  **Implementation:** Build the core logic and UI iteratively with **Claude**.
4.  **Algorithmic Optimization:** Refine heavy backend logic or math with **DeepSeek**.
5.  **Review:** Use your own **human expertise** to audit, test, and commit the code.

---

## What's Inside This Repo

A drop-in toolkit lives under [`vibe-agent-framework/`](vibe-agent-framework/) — copy
it into any project to instantly configure any AI coding agent with battle-tested
2026 best practice.

| Path | What it is | When to read it |
| --- | --- | --- |
| [vibe-agent-framework/AGENTS.md](vibe-agent-framework/AGENTS.md) | The universal agent contract (open standard) | First file any agent loads |
| [vibe-agent-framework/docs/universal-principles.md](vibe-agent-framework/docs/universal-principles.md) | The 9 pillars of vibe coding | Before starting *any* feature |
| [vibe-agent-framework/docs/workflow-guide.md](vibe-agent-framework/docs/workflow-guide.md) | The 6-phase loop (Plan → Load → Generate → Verify → Save → Handoff) | Reference during every session |
| [vibe-agent-framework/docs/spec-template.md](vibe-agent-framework/docs/spec-template.md) | Architecture-first planning template | Phase 1 of every feature |
| [vibe-agent-framework/docs/context-template.md](vibe-agent-framework/docs/context-template.md) | Session handoff template | Phase 6 of every session |
| [vibe-agent-framework/llm-rules/](vibe-agent-framework/llm-rules/) | 8 LLM-specific rulesets (Claude, GPT, Gemini, DeepSeek, Grok, Copilot, Mistral, Llama) | When picking the right model |
| [vibe-agent-framework/language-rules/](vibe-agent-framework/language-rules/) | 10 language rulesets (Python, TS, JS, Rust, Go, Java, C#, SQL, PHP, Bash) | When generating code in that language |
| [vibe-agent-framework/.cursorrules](vibe-agent-framework/.cursorrules), [.windsurfrules](vibe-agent-framework/.windsurfrules), [.traerules](vibe-agent-framework/.traerules) | IDE-specific configs derived from `AGENTS.md` | Drop into the IDE's expected location |

If you're using **Claude Code** in this repo itself, see [CLAUDE.md](CLAUDE.md) for
how to navigate. The framework folder is the deliverable; the root README is the
philosophy doc.

## Quickstart

```bash
# 1. Copy the framework into your project
cp -r vibe-agent-framework/* /path/to/your/project/

# 2. Open your editor and tell the agent:
#    "Read AGENTS.md, then docs/workflow-guide.md, then the rule file for the
#     language we're working in. Confirm when ready."

# 3. Fill out docs/spec-template.md.

# 4. Run the 6-phase loop. Commit each verified chunk.
```
