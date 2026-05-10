# Mistral / Codestral — Vibe Coding Rules & Strategies

> **Role:** The Privacy-First European Powerhouse
> **Best Models (2026):** Mistral Large 3, Codestral 2.0

---

## Model Personality Profile

Mistral models are the top choice for **privacy-sensitive and regulated environments** (GDPR, HIPAA). In 2026, Codestral 2.0 is Mistral's specialized coding model — optimized for code completion, generation, and fill-in-the-middle (FIM) tasks. Mistral models can be self-hosted, making them ideal for air-gapped and enterprise environments.

**Strengths:** GDPR-compliant (EU-based), self-hostable, excellent code completion (FIM), multilingual.
**Weaknesses:** Smaller knowledge base than frontier US models; may lag on very latest framework knowledge.

---

## ✅ Core Rules for Mistral / Codestral

### Rule 1: Use for Privacy-Sensitive Workloads
Mistral is the right choice when:
- Your codebase contains proprietary business logic that cannot leave your infrastructure
- You operate in a GDPR/HIPAA-regulated environment
- Your company policy prohibits sending code to US-based cloud AI services
- You need an air-gapped local development environment

### Rule 2: Use Codestral for Fill-in-the-Middle (FIM)
Codestral excels at FIM — completing code between existing blocks:
```python
# Beginning of function
def process_order(order_id: str, user_id: str) -> OrderResult:
    order = get_order(order_id)
    
    # [CODESTRAL: Fill in validation and processing logic here]
    
    return OrderResult(success=True, order=order)
```

### Rule 3: Provide Explicit Language/Framework Context
Because Mistral may have less exposure to cutting-edge framework updates, always specify versions:
```
I am using Python 3.12, FastAPI 0.115, and SQLAlchemy 2.0 with async sessions.
Do NOT use deprecated SQLAlchemy 1.x patterns.
Use the modern SQLAlchemy 2.0 style: `async with AsyncSession() as session`.
```

### Rule 4: Self-Hosting Configuration
For teams running Mistral locally via Ollama or vLLM, establish a system prompt in your configuration:
```
You are a senior software engineer. Always write production-quality code.
Never truncate code. Always use the language version and libraries specified.
If uncertain about a library API, state your uncertainty explicitly.
```

### Rule 5: Use for Multilingual / International Projects
Mistral's European training data makes it excellent for:
- Translating code comments and documentation to/from French, German, Spanish, Italian
- Handling Unicode edge cases in internationalized applications
- Generating locale-aware code patterns

---

## 🚫 Common Mistakes to Avoid

| Mistake | Instead |
|---------|---------|
| Assuming it knows the latest framework releases | Always specify exact library versions |
| Using Mistral for non-privacy-sensitive work where Claude excels | Use Mistral specifically when privacy is the constraint |
| Not configuring a system prompt for self-hosted instances | Always set a system prompt in Ollama/vLLM configs |
