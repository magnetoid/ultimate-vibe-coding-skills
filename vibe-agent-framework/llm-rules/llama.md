# Llama 3 (Meta) — Vibe Coding Rules & Strategies

> **Role:** The Local, Air-Gapped, Cost-Free Workhorse
> **Best Models (2026):** Llama 3.3 70B, Llama 3.3 8B (fast local), Code Llama 3

---

## Model Personality Profile

Llama 3 models are the gold standard for **local, private, cost-free AI coding**. Running via Ollama, LM Studio, or vLLM, Llama gives you frontier-quality coding assistance with zero API costs and zero data leaving your machine. In 2026, Llama 3.3 70B delivers near-frontier performance for most coding tasks on capable hardware.

**Strengths:** Zero cost, fully private, offline-capable, excellent for automated pipelines, no rate limits.
**Weaknesses:** Requires local hardware (16-80GB RAM depending on model size), less current knowledge cutoff than cloud models, needs careful prompting to maintain quality.

---

## ✅ Core Rules for Llama 3 (Local)

### Rule 1: Always Set a Strong System Prompt
Without a system prompt, Llama can be overly casual or verbose. Configure it in Ollama's `Modelfile` or your application's system prompt:
```
You are a senior software engineer. Write production-quality, secure, and 
maintainable code. Never truncate code or use placeholders. 
If you are unsure about a specific library API, say so explicitly rather than guessing.
Follow best practices for the specified language and version.
```

### Rule 2: Choose the Right Model Size for Your Hardware

| Hardware | Recommended Model | Speed |
|----------|------------------|-------|
| 16GB RAM (M-series Mac) | Llama 3.3 8B Q8 | Fast |
| 32GB RAM | Llama 3.3 14B Q4 | Moderate |
| 64GB RAM | Llama 3.3 70B Q4 | Good |
| GPU (24GB VRAM) | Llama 3.3 70B Q8 | Fast |

### Rule 3: Use for Automated Batch Processing
Llama's no-rate-limit advantage makes it ideal for automated pipelines:
- Bulk docstring generation for entire codebases
- Automated code formatting and style fixes
- Mass unit test generation for legacy functions
- Automated code review scripts

```bash
# Example: Generate docstrings for all Python files
for file in src/**/*.py; do
  ollama run llama3.3 "Generate NumPy-style docstrings for all undocumented 
  functions in this file. Return only the updated file:\n$(cat $file)" > "$file.new"
done
```

### Rule 4: Specify Library Versions Explicitly
Llama has a knowledge cutoff and may not know the latest APIs. Always specify:
```
I am using React 19.1, Next.js 15 App Router, TypeScript 5.7.
Do NOT use deprecated React patterns (no class components, no legacy context).
Use the modern React 19 `use()` hook for data fetching where appropriate.
```

### Rule 5: Use Structured Prompting for Consistency
Llama benefits from clear structure (though less critical than Claude):
```
TASK: Generate a REST API endpoint
LANGUAGE: TypeScript (strict mode)
FRAMEWORK: Express 5.x
REQUIREMENT: POST /api/users — creates a new user with name and email
VALIDATION: Zod schema validation on request body
ERROR HANDLING: Return typed JSON error responses with appropriate HTTP status codes
OUTPUT: Complete, runnable TypeScript file only. No prose.
```

### Rule 6: Implement a Local Quality Gate
Since Llama may be less reliable than cloud frontier models, set up automated quality checks:
- **TypeScript:** Run `tsc --noEmit` immediately after generation
- **Python:** Run `ruff check` + `mypy` immediately after generation
- **Any language:** Run existing test suite against generated code

---

## 🚫 Common Mistakes to Avoid

| Mistake | Instead |
|---------|---------|
| No system prompt | Always configure a strict system prompt in Modelfile |
| Using Llama 8B for complex multi-file refactoring | Use 70B for complex tasks; 8B for simple completions |
| Not verifying generated code with type checkers | Auto-run `tsc` or `mypy` after every generation |
| Assuming it knows the latest library syntax | Always specify exact versions and any recent changes |
| Using it for tasks requiring real-time knowledge | Llama is offline; use Grok for current ecosystem info |
