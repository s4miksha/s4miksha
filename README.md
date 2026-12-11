## Samiksha Tudayekar

**AI security · Application & API security · Building agentic AI in production**

I build and run AI products end to end at Otomeyt AI in Bengaluru: LLM pipelines and agents,
Next.js/React frontends, Python/FastAPI services and AWS infrastructure.
MCA in cybersecurity and ethical hacking, PES University.

I work where AI engineering meets application security: **how AI agents get attacked, and how
to build them so they stay safe even when the model is fooled.** Most of what I publish here
comes out of securing systems I built myself.

### Projects

- **[`agent-security-lab`](https://github.com/samtud05/agent-security-lab)**: indirect prompt
  injection and excessive agency (OWASP LLM01 / LLM06) against an AI shop assistant. A vulnerable
  agent, a secured agent with least-privilege tools, provenance tracking, human approval and an
  audit log, plus exploits and tests in CI
- **[`auditing-ai-generated-code`](https://github.com/samtud05/auditing-ai-generated-code)**: an AppSec
  audit of an AI-generated FastAPI app. 12 findings (SQLi, BOLA, hardcoded JWT secret,
  privilege escalation) with CVSS scores, working exploits and a remediated version
- **[`fastapi-authz-probe`](https://github.com/samtud05/fastapi-authz-probe)**: reads an OpenAPI
  schema and tests every endpoint with two users' credentials to surface broken object-level
  authorization (BOLA / IDOR). Read-only by design
- **[`semgrep-fastapi-nextjs`](https://github.com/samtud05/semgrep-fastapi-nextjs)**: custom Semgrep
  rules for this stack: missing `Depends()` guards, permissive CORS, SQLi, JWT issues,
  SSRF, `NEXT_PUBLIC_` secret leakage

### Focus

`OWASP LLM Top 10` · `OWASP API Security Top 10` · `AI agent security` · `prompt injection` ·
`authentication & access control` · `secure code review` · `SAST / DAST in CI` · `threat modeling`

### Stack

Python · FastAPI · LLM APIs & agents · TypeScript · React · Next.js · PostgreSQL · AWS · Docker

📍 Bengaluru, India · ✉️ tudayekar05@gmail.com · [LinkedIn](https://www.linkedin.com/in/samiksha-tudayekar11)
