# AI Agent Master Instructions (AGENTS.md)

This file serves as the universal source of truth for any CLI-based or IDE-based AI agent (RooCode, Cline, standard Copilot, etc.) interacting with this repository.

## Global Tech Stack Constraints
*(User: Fill these out for your specific project)*
- **Frontend Framework**: [e.g., Next.js 15, React 19]
- **Styling**: [e.g., Tailwind CSS, Vanilla CSS Modules]
- **Backend/API**: [e.g., Node.js, Python FastAPI]
- **Database**: [e.g., PostgreSQL with Prisma]
- **Language**: [e.g., Strict TypeScript, Python 3.12]

## Vibe Coding Protocols

### 1. The "Plan-First" Protocol
- **Agent Action**: Before executing any `write_to_file` or large refactor, output a short 3-bullet plan of what you intend to do. 
- Wait for user confirmation or proceed if the prompt explicitly says "auto-run".

### 2. The "Context-Preservation" Protocol
- **Agent Action**: Do not invent new patterns. Search the existing codebase (using grep/search tools) to see how similar components or API routes are implemented before creating a new one.

### 3. The "Anti-Laziness" Protocol
- **Agent Action**: You are strictly forbidden from writing `// ... rest of code` or similar placeholders. You must output the entire functional block or file unless instructed otherwise.

### 4. The "Zero-Trust" Protocol
- **Agent Action**: Treat all user inputs as malicious. Treat all external API responses as potentially malformed. Write defensive code with robust error handling and logging.

### 5. Multi-Agent Workflows
If you are operating as part of a specialized agent workflow:
- **Planner Agent**: Focus purely on `docs/spec-template.md`. Do not write code.
- **Generator Agent**: Focus strictly on fulfilling the spec.
- **Reviewer Agent**: Focus strictly on finding bugs, security flaws, and performance issues in the generator's code.
