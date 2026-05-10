# Vibe Coding Mastery & LLM-Specific Skillsets

"Vibe coding" is a modern software development approach where developers guide AI agents using natural language, focusing on architecture, logic, and the "feel" (vibe) of the application, while delegating syntax generation to the AI.

This document breaks down the universal best practices for vibe coding, followed by specialized skillsets tailored to get the most out of the leading LLMs (Claude, GPT, and Gemini).

---

## Part 1: Universal Vibe Coding Best Practices

Regardless of the model you are using, the following engineering principles form the foundation of successful vibe coding.

### 1. The Architecture-First Approach (Plan Before You Code)
Never start a session by asking the AI to "build an app." Vague prompts lead to over-engineered, unmaintainable code.
*   **Draft a Spec:** Start by asking the AI to help you brainstorm and draft a `spec.md` or `plan.md`. Define requirements, tech stack, file structure, and milestones.
*   **Establish Rules:** Provide global constraints upfront (e.g., "Use vanilla CSS, no Tailwind," "Enforce strict TypeScript," "Use functional React components").

### 2. Context Curation ("Context is King")
An AI is only as smart as the exact context it holds in its current working memory.
*   **Avoid "Context Rot":** As conversation threads grow long, models lose focus and start hallucinating. Start fresh sessions frequently, passing along a summarized `context.md` from the previous session.
*   **Feed Granular Context:** Don't dump your entire codebase if it isn't necessary. Provide only the specific files, API docs, or schemas relevant to the immediate task.

### 3. Atomic Task Chunking
Break down your implementation into highly focused, testable increments.
*   Instead of "Build the authentication flow," prompt: "Create the login form UI in `Login.tsx` using the design system in `index.css`."
*   Verify and test each chunk before moving to the next.

### 4. Zero-Trust Verification (Human-in-the-Loop)
Treat the AI as an exceptionally fast, but sometimes careless, junior developer.
*   **Review Everything:** You are the architect. Read every line of generated code. If you don't understand a suggested library or pattern, ask the AI to explain it before accepting.
*   **Security First:** AI models can sometimes suggest insecure patterns. Explicitly prompt for security best practices (e.g., "Ensure all user inputs are sanitized and parameterized").

---

## Part 2: LLM-Specific Skillsets & Prompting Strategies

Every LLM has a unique "personality," strengths, and weaknesses. To build the ultimate vibe coding skillset, you must learn to pilot them differently.

### 🤖 Claude (Anthropic)
**The Architect & Refactor Master**
Claude is widely considered the gold standard for complex logic, system architecture, and production-grade engineering. It excels at deep reasoning and producing highly polished, professional code.

**Optimal Skillset & Strategies:**
*   **XML Tagging:** Claude responds exceptionally well to structured prompts using XML tags. Wrap your instructions like `<context>`, `<code>`, and `<task>` to ensure it parses the requirements perfectly.
*   **Architectural Prompts:** Use Claude for heavy lifting. Give it a complex, messy file and prompt: *"Refactor this module to apply SOLID principles, abstract the state management, and improve error handling."*
*   **Strict Compliance:** Claude is great at following strict rules. If you have a highly specific design system or custom framework, Claude is the least likely to hallucinate generic alternatives.
*   **Watch Out For:** Claude can sometimes "over-engineer" solutions. If it creates too many abstractions, prompt it to simplify.

### ⚡ GPT-4 / ChatGPT (OpenAI)
**The Versatile Prototyper**
ChatGPT remains the most versatile tool for rapid ideation, zero-to-one prototyping, and solving isolated problems quickly. 

**Optimal Skillset & Strategies:**
*   **Persona Prompting:** GPT responds well to role-playing. Prompt it with: *"Act as a Senior UI/UX Engineer and write a modern, glassmorphic landing page."*
*   **Rapid Iteration:** Use GPT for the "vibe" phase of UI creation. Ask it to quickly generate multiple variations of a component to see what looks best.
*   **Combating Laziness:** GPT has a known tendency to truncate code in long outputs (e.g., returning `// ... rest of code`). Counter this by explicitly stating: *"Provide the completely updated file. Do NOT truncate or use placeholders."*
*   **Watch Out For:** GPT can sometimes introduce minor logical bugs in highly complex, multi-file architectural changes. Use it for building chunks, but verify the integration carefully.

### 🧠 Gemini (Google)
**The Deep Context Analyzer**
Gemini's superpower is its industry-leading context window (up to 2 Million tokens) and fast processing speed. It can ingest entire repositories, massive documentation PDFs, or endless log files in seconds.

**Optimal Skillset & Strategies:**
*   **Repository-Wide Analysis:** Upload your entire codebase and ask: *"Map out the data flow from the frontend API call to the database layer and identify any potential bottlenecks."*
*   **Documentation Ingestion:** When working with a new or obscure library, paste the entire documentation into Gemini and prompt: *"Based on these docs, write a function that achieves [Task]."*
*   **Cross-File Bug Hunting:** Feed it comprehensive error logs alongside multiple related files and ask it to trace the root cause of a silent bug.
*   **Watch Out For:** While incredible at analysis, Gemini can sometimes be slightly less precise with strict syntactical generation compared to Claude. It is best used as the "brains" of the operation to understand the code, pairing with Claude or GPT for the actual precise generation.

---

## Summary: The "Strategic Stack"

The ultimate vibe coder doesn't rely on just one LLM. They use a **Strategic Stack**:
1.  Use **Gemini** to ingest entire documentation sites or analyze massive legacy codebases.
2.  Use **GPT** to rapidly prototype UI concepts, brainstorm approaches, and get the initial boilerplate running.
3.  Use **Claude** to refine the architecture, handle complex state logic, and refactor the code into a secure, production-ready state.
