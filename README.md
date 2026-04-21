# AI Security Audit Prompt Pack

> 7 battle-tested prompts to audit your codebase for credential leaks in under 15 minutes using any AI coding assistant.

When a platform like Vercel, GitHub, or npm announces a security incident, you need to know your blast radius **in minutes, not days**. This prompt pack gives you the exact framework to do that.

## Why This Exists

On April 21, 2026, a Vercel security incident triggered an emergency audit of our production codebase. Using AI coding assistants, we completed a comprehensive credential exposure audit in **under 15 minutes** that would have taken a security team hours manually.

We found:
- An API key committed to git 6 weeks earlier that nobody noticed
- 3 tokens leaked into AI session logs
- 2 JWT secrets with weak fallback defaults in Docker Compose
- 2 `.env` files accidentally tracked in git

**Every one of these would have been missed by a manual review focused only on the breached platform.**

This prompt pack is the exact framework we used — generalized so any team can use it.

---

## The Problem

Modern dev teams have credentials scattered across:
- `.env` files (sometimes accidentally committed to git)
- Docker Compose files with hardcoded fallback defaults
- CI/CD workflow configs
- **AI session logs and handover documents** (this is the new one nobody checks)
- Local config files that never get audited

---

## Quick Start

Copy the **Meta-Prompt** into your AI coding assistant (Claude Code, Cursor, Copilot, Windsurf, etc.) and let it run:

```
I need to perform an emergency security audit of my codebase.
A [platform/service] security incident has been reported and I need
to assess our exposure.

Act as a security incident responder. Your priorities are:

1. CONTAIN: Find all credentials that could be compromised
2. ASSESS: Determine blast radius (git history, not just current files)
3. CLASSIFY: Tier 1 (rotate now), Tier 2 (fix today), Tier 3 (prevent)
4. REMEDIATE: Generate the exact commands/changes needed

Search patterns to use:
- File patterns: .env*, docker-compose*, *.yml, *config*, *secret*
- Content patterns: API_KEY, SECRET, TOKEN, PASSWORD, PRIVATE_KEY,
  DATABASE_URL, sk-, ghp_, AKIA, Bearer
- Git history: git log --all -S for each pattern
- AI logs: .ai/, handover files, session logs

For each finding report:
- Severity (CRITICAL/HIGH/MEDIUM/LOW)
- Location (file:line)
- Exposure vector (git committed / local only / CI/CD / client bundle)
- Blast radius (what an attacker could do with this credential)
- Recommended action and verification step

Start with the broadest scan, then drill into each finding.
```

For deeper, targeted audits, use the individual prompts below.

---

## The 7 Prompts

### Prompt 1: Initial Blast Radius Assessment

Use this first. It gives you the broadest view of credential exposure.

```
SECURITY INCIDENT: [Platform name] has reported a potential credential leak.

Investigate my codebase for exposure:

1. Find ALL configuration files for [platform]: config files, project files,
   deployment configs, CI/CD references
2. Check if any platform tokens or API keys are hardcoded in source files
3. Check if any .env files are tracked in git (git ls-files | grep -i env)
4. Search for hardcoded credentials using these patterns:
   - API_KEY, SECRET, TOKEN, PASSWORD, PRIVATE_KEY
   - DATABASE_URL, REDIS_URL, CONNECTION_STRING
   - Platform-specific prefixes (VERCEL_, GITHUB_, STRIPE_, etc.)
5. Check .gitignore coverage for sensitive file patterns
6. Report findings with severity: CRITICAL / HIGH / MEDIUM / LOW

Focus on what's IN GIT (exposed to anyone with repo access) vs what's
LOCAL ONLY (exposed only if machine is compromised).
```

### Prompt 2: Git History Credential Scan

The most overlooked vector. Removing a file from HEAD doesn't remove it from git history.

```
Search the git history of this repository for accidentally committed secrets:

1. Check if any .env files were EVER committed (even if later removed):
   git log --all --diff-filter=A -- "*.env*"

2. Search commit diffs for credential patterns:
   git log --all -S "sk-" --oneline
   git log --all -S "ghp_" --oneline
   git log --all -S "sk_live_" --oneline
   git log --all -S "AKIA" --oneline  (AWS keys)

3. Check for large secrets in recent commits:
   git log --all -p --since="6 months ago" | grep -E "(api_key|secret|token|password)\s*[:=]"

4. Identify which commits need to be cleaned from history

Remember: removing a file from HEAD doesn't remove it from git history.
Anyone who clones the repo can still access it.
```

### Prompt 3: Docker Compose Secret Audit

Docker Compose files are a credential graveyard. Check for the "weak default" anti-pattern.

```
Audit all Docker Compose files for credential hygiene:

1. Find all docker-compose*.yml files in the project
2. For each file, check:
   a. Are passwords/secrets using ${VAR} substitution? (GOOD)
   b. Are there hardcoded fallback defaults like ${VAR:-weak_default}? (BAD)
   c. Are database URLs containing passwords hardcoded? (CRITICAL)
   d. Are JWT secrets, API keys, or tokens hardcoded? (CRITICAL)
   e. Are ports bound to 0.0.0.0 instead of 127.0.0.1? (MEDIUM)

3. Check for the "weak default" anti-pattern:
   ${JWT_SECRET:-change_me_in_production}  <-- This WILL be used if env is unset

4. Verify database ports are not exposed externally:
   ports: "5432:5432"     <-- BAD (exposed to world if Docker bypasses firewall)
   ports: "127.0.0.1:5432:5432"  <-- GOOD (localhost only)

Report each finding with the file, line number, and recommended fix.
```

**Key insight**: Docker bypasses UFW/firewall rules. `ports: "5432:5432"` exposes your database to the internet even if your firewall says otherwise. Only the `DOCKER-USER` iptables chain can filter Docker traffic.

### Prompt 4: Next.js / Frontend Environment Variable Exposure

Anything prefixed `NEXT_PUBLIC_` gets baked into the JavaScript bundle sent to browsers.

```
Audit all Next.js (or Vite/CRA) projects for client-side secret exposure:

1. Find all next.config.js/mjs/ts files
2. Check the `env: {}` block — anything here gets inlined into client JavaScript
3. Find all NEXT_PUBLIC_* environment variables across the codebase
4. Verify NONE of these contain actual secrets:
   - NEXT_PUBLIC_API_KEY  <-- Only OK if it's a public/anon key
   - NEXT_PUBLIC_SECRET   <-- NEVER OK
   - NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY  <-- OK (publishable keys are public)
   - NEXT_PUBLIC_STRIPE_SECRET_KEY  <-- CRITICAL EXPOSURE

5. Check API route files for secrets that might leak in error responses
6. Check if source maps are deployed to production (they expose your code)

For Vite: check VITE_* prefix variables
For Create React App: check REACT_APP_* prefix variables

Rule: If it starts with NEXT_PUBLIC_, it WILL be in the browser JavaScript bundle.
```

### Prompt 5: CI/CD Pipeline Credential Audit

Your CI/CD pipeline has secrets. Are they leaking through build args, logs, or artifacts?

```
Audit CI/CD workflows for credential exposure:

1. Find all workflow files:
   .github/workflows/*.yml
   .gitlab-ci.yml
   Jenkinsfile
   .circleci/config.yml

2. For each workflow, check:
   a. Are secrets referenced via ${{ secrets.NAME }}? (GOOD)
   b. Are any tokens hardcoded in the YAML? (CRITICAL)
   c. Are secrets passed as build args visible in Docker layer history?
   d. Are artifact uploads potentially including .env files?
   e. Are logs printing secret values (echo $SECRET)?

3. Check for the Docker build arg leak:
   ARG NPM_TOKEN        <-- This gets baked into image layer history
   RUN echo $NPM_TOKEN  <-- Visible in docker history

4. Verify GitHub Actions permissions are minimal:
   permissions:
     contents: read      <-- Good: minimal
     contents: write     <-- Why? Only if needed

5. Check for third-party actions that might exfiltrate secrets
```

### Prompt 6: AI Session Log Credential Scrub

**This is the one nobody talks about.** AI coding assistants generate session logs, handover documents, and audit trails that capture your terminal output — including credentials.

```
AI coding assistants (Copilot, Claude, Cursor, Windsurf, etc.)
generate session logs, handover documents, and audit trails that may
contain credentials from your terminal output.

Audit for credential leakage in AI-generated files:

1. Search for AI session/handover files:
   find . -path "*/.ai/*" -name "*.md" -o -name "*.log" -o -name "*.json"
   find . -name "HANDOVER*" -o -name "*handover*" -o -name "*session*"
   find . -name ".claude*" -path "*/logs/*"
   find . -name ".cursor*" -path "*/logs/*"

2. Search these files for credential patterns:
   grep -rn "sk-" .ai/ --include="*.md" --include="*.log"
   grep -rn "ghp_" .ai/
   grep -rn "sk_live_" .ai/
   grep -rn "Bearer " .ai/
   grep -rn "password" .ai/ (case insensitive)

3. Check if any AI-generated files are committed to git:
   git ls-files -- "*.ai/*" "*handover*" "*session*"

4. These files often contain:
   - Copy-pasted terminal output with tokens
   - curl commands with Authorization headers
   - Docker inspect output with environment variables
   - SSH commands with embedded credentials

RECOMMENDATION: Add a scrubber that redacts patterns like:
sk-or-v1-*, ghp_*, sk_live_*, sk_test_*, Bearer *, AKIA*
BEFORE writing to any log or handover file.
```

### Prompt 7: Remediation Plan Generator

After findings are in, generate a structured remediation plan.

```
Based on the security findings, generate a prioritized remediation plan:

For each finding, classify:

TIER 1 - ROTATE NOW (manual, human must do):
- Any credential that is committed to git or exposed publicly
- Any credential for payment processing (Stripe, PayPal)
- Any credential with write access to infrastructure

TIER 2 - FIX TODAY (can be automated):
- Hardcoded secrets in source files (replace with env vars)
- .env files tracked in git (git rm --cached)
- Weak fallback defaults in compose files

TIER 3 - PREVENTIVE CONTROLS (this week):
- Pre-commit hooks to block credential commits
- Log scrubbers for AI session files
- .gitignore audit across all repos
- Secret scanning in CI/CD pipeline

For each item, provide:
1. The exact command or code change needed
2. How to verify the fix worked
3. What might break if we do this wrong
4. The order of operations (update consumers BEFORE revoking old keys)

Generate as a work order with checkboxes for tracking.
```

---

## Credential Patterns by Platform

Adapt the scan patterns to your stack:

| Platform | Pattern | Example |
|----------|---------|---------|
| OpenAI | `sk-` | `sk-proj-abc123...` |
| Anthropic | `sk-ant-` | `sk-ant-api03-abc...` |
| OpenRouter | `sk-or-v1-` | `sk-or-v1-abc123...` |
| GitHub PAT | `ghp_` | `ghp_aBcDeFgHiJkLmN...` |
| GitHub Fine-grained | `github_pat_` | `github_pat_11ABC...` |
| Stripe Secret | `sk_live_`, `sk_test_` | `sk_live_51ABC...` |
| Stripe Publishable | `pk_live_`, `pk_test_` | (these are public, OK to commit) |
| AWS | `AKIA` | `AKIAIOSFODNN7EXAMPLE` |
| GCP | `AIza` | `AIzaSyDaGmWKa4JsXZ-...` |
| Azure | Key Vault refs | Check `AZURE_*` env vars |
| Vercel | `vercel_` | Check `.vercel/` directories |
| Supabase | `sbp_`, `eyJhbG...` | `sbp_abc123...` |
| Firebase | `AIza` (same as GCP) | Check `firebase.json` |
| Twilio | `SK` | `SK1234abcd...` |
| SendGrid | `SG.` | `SG.abc123...` |
| Slack | `xoxb-`, `xoxp-` | `xoxb-123-456-abc...` |
| Docker Hub | `dckr_pat_` | `dckr_pat_abc123...` |
| npm | `npm_` | `npm_abc123...` |
| JWT secrets | Custom | Check `JWT_SECRET`, `JWT_REFRESH_SECRET` |
| Database URLs | `postgres://`, `mysql://`, `mongodb+srv://` | Check for passwords in URL |

---

## Preventive Controls Worth Implementing

### 1. Pre-commit Secret Scanner (shell hook)

```bash
#!/bin/bash
# .git/hooks/pre-commit or via husky/lint-staged

PATTERNS="sk-|ghp_|github_pat_|sk_live_|sk_test_|AKIA|AIza|SG\.|xoxb-|xoxp-|dckr_pat_|npm_"

if git diff --cached --diff-filter=ACM | grep -qE "$PATTERNS"; then
  echo "BLOCKED: Potential secret detected in staged changes."
  echo "Run: git diff --cached | grep -nE '$PATTERNS'"
  echo "Remove the secret and try again."
  exit 1
fi
```

### 2. AI Log Scrubber

```bash
#!/bin/bash
# Run on any log/handover file before writing

SCRUB_PATTERNS=(
  's/sk-or-v1-[a-f0-9]{64}/sk-or-v1-[REDACTED]/g'
  's/sk-ant-[a-zA-Z0-9_-]{20,}/sk-ant-[REDACTED]/g'
  's/sk-proj-[a-zA-Z0-9_-]{20,}/sk-proj-[REDACTED]/g'
  's/ghp_[a-zA-Z0-9]{36}/ghp_[REDACTED]/g'
  's/github_pat_[a-zA-Z0-9_]{22,}/github_pat_[REDACTED]/g'
  's/sk_live_[a-zA-Z0-9]{24,}/sk_live_[REDACTED]/g'
  's/sk_test_[a-zA-Z0-9]{24,}/sk_test_[REDACTED]/g'
  's/AKIA[A-Z0-9]{16}/AKIA[REDACTED]/g'
)

for pattern in "${SCRUB_PATTERNS[@]}"; do
  sed -i "$pattern" "$1"
done
```

### 3. .gitignore Essentials

```gitignore
# Environment files
.env
.env.*
!.env.example
!.env.*.example

# Platform configs with credentials
.vercel/
.netlify/
.firebase/

# AI session files
.ai/ops-audit.log
.ai/sessions/
*.handover.md

# IDE and tool secrets
.vscode/settings.json
.idea/
```

---

## How to Adapt for Your Stack

1. **Replace credential patterns** with your providers (see table above)
2. **Add your deployment platform** (Railway, Fly.io, Render, etc.) to Prompt 1
3. **Add your AI tools** (Cursor stores logs in `.cursor/`, Copilot in its own dirs)
4. **Run the git history scan** (Prompt 2) — this is where 80% of real exposure lives
5. **Set up the pre-commit hook** — catching secrets before commit is 100x cheaper than after

---

## Tools That Complement This

| Tool | Purpose |
|------|---------|
| [gitleaks](https://github.com/gitleaks/gitleaks) | Automated secret scanning for git repos |
| [truffleHog](https://github.com/trufflesecurity/trufflehog) | Deep credential scanning including git history |
| [git-secrets](https://github.com/awslabs/git-secrets) | AWS-focused pre-commit secret prevention |
| [detect-secrets](https://github.com/Yelp/detect-secrets) | Yelp's baseline-aware secret detection |
| GitHub Secret Scanning | Built-in for GitHub repos (enable in Settings > Security) |
| [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/) | Remove secrets from git history |
| `git filter-repo` | Modern alternative to BFG for history rewriting |

---

## License

MIT - Use freely, share widely. Security benefits everyone.

---

*Born from a real incident response. Battle-tested on a production platform. If this saves your team even 30 minutes during an incident, it was worth sharing.*
