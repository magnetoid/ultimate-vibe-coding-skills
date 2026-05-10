# GitHub Copilot — Vibe Coding Rules & Strategies

> **Role:** The IDE-Native Team Collaborator
> **Interfaces (2026):** VS Code, JetBrains, Neovim, GitHub.com

---

## Model Personality Profile

GitHub Copilot in 2026 is more than autocomplete — it's a full agentic tool embedded in your existing IDE. It operates on the context of your open files and workspace. Its strength is **low-friction, in-editor assistance** that respects your existing project conventions without requiring context switching.

**Strengths:** Deep IDE integration, repo-aware context, enterprise governance, Copilot Workspace for multi-file edits.
**Weaknesses:** Less powerful reasoning than standalone Claude or o3; needs good instruction files to stay on-brand.

---

## ✅ Core Rules for GitHub Copilot

### Rule 1: Create a `copilot-instructions.md` File
Place this in `.github/copilot-instructions.md` or the project root. Copilot reads this automatically:
```markdown
# Copilot Instructions

## Tech Stack
- Framework: Next.js 15 App Router
- Language: TypeScript (strict mode, no `any`)
- Styling: Tailwind CSS v4
- Database: PostgreSQL with Prisma ORM

## Coding Standards
- Use `const` over `let` unless reassignment is required.
- All async functions must have explicit error handling with try/catch.
- Validate all API inputs using Zod schemas.
- Never hardcode secrets — use environment variables from `.env`.

## Architectural Patterns
- API routes: Use Next.js route handlers in `app/api/`.
- Follow the repository pattern for all database access.
- Use React Server Components by default; only use client components when necessary.
```

### Rule 2: Use `/clear` Between Unrelated Tasks
Copilot accumulates context from your conversation. Clear it between unrelated tasks to prevent context contamination:
```
/clear
```

### Rule 3: Reference Existing Files for Pattern Consistency
Before generating new code, reference existing implementations:
```
#file:src/api/users.ts
Generate a new route handler for `products` following the same exact pattern 
as the `users` route above. Use the same error handling and response format.
```

### Rule 4: Use Copilot Workspace for Multi-File Features
For complex features requiring changes across multiple files, use Copilot Workspace:
- Describe the feature in natural language
- Review the generated plan before accepting any edits
- Edit the plan if it proposes changes to files you don't want modified

### Rule 5: Use `/explain` and `/doc` for Legacy Code
```
/explain
Why does this authentication middleware use a double-checked locking pattern?
Is this still necessary in Node.js 22?
```

```
/doc
Generate comprehensive JSDoc comments for this entire service class.
Include parameter types, return values, and thrown exceptions.
```

### Rule 6: Enterprise & Privacy Rules
- **Never paste proprietary business logic** into public AI sessions.
- Use **Copilot for Business** or **Enterprise** for private model routing.
- Enable **content exclusions** in settings for files containing secrets.

---

## 🚫 Common Mistakes to Avoid

| Mistake | Instead |
|---------|---------|
| No instruction file | Create `.github/copilot-instructions.md` |
| Mixing unrelated tasks in one session | Use `/clear` between different features |
| Not referencing existing patterns | Use `#file:` to anchor new code to existing examples |
| Merging code without review | Always diff and review before accepting suggestions |
