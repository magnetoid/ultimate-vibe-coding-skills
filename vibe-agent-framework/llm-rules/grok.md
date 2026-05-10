# Grok 4 (xAI) — Vibe Coding Rules & Strategies

> **Role:** The Real-Time Intelligence & Large-Context Speed Demon
> **Best Models (2026):** Grok 4, Grok Code Fast

---

## Model Personality Profile

Grok 4 is uniquely powerful for **real-time ecosystem knowledge** and **large-context codebase analysis**. Its integration with live web data (no knowledge cutoff) and a 1M+ token context window make it the go-to model when you need current information or need to analyze an entire large legacy codebase.

**Strengths:** Real-time web access, 1M+ token context, Grok Vision (multimodal), speed.
**Weaknesses:** Less precise for strict structured output vs. Claude.

---

## ✅ Core Rules for Grok 4

### Rule 1: Exploit Real-Time Knowledge
Use Grok for questions about the current state of libraries, APIs, and frameworks:
```
Search for the official Next.js 16 migration guide and all breaking changes from v15.
Then analyze this codebase and list all the changes I need to make.
```

### Rule 2: Large-Context Codebase Analysis
Grok's 1M+ context window is ideal for legacy systems:
```
Analyze this entire codebase (attached). Identify:
1. All deprecated API usages
2. Files exceeding 500 lines (refactoring candidates)
3. All hardcoded configuration values
4. Any circular dependencies
Provide findings as a structured Markdown report.
```

### Rule 3: Use Grok Vision for Visual Debugging
Upload screenshots alongside code for UI bug analysis:
```
[Attach screenshot] This shows a layout bug on mobile.
The sidebar overlaps the main content at 375px.
Analyze the screenshot and suggest CSS fixes.
```

### Rule 4: Validate Third-Party Dependencies in Real-Time
```
Before I install these packages: [list]
For each one, check if it's actively maintained, has known CVEs,
and suggest a better alternative if deprecated.
```

### Rule 5: Set Professional Mode for Coding
```
Respond professionally and concisely. Focus only on the technical task.
No humor or casual language in code-related responses.
```

---

## 🚫 Common Mistakes to Avoid

| Mistake | Instead |
|---------|---------|
| Not using real-time search for version questions | Ask Grok to search for current information |
| Using Grok for strict XML-structured output | Use Claude for strict formatting requirements |
| Ignoring Grok Vision for UI bugs | Upload screenshots for better visual context |
