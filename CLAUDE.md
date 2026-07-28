# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# Part I: Developer Guide

## Project Overview

**ai-job-search** is a universal, Claude-Code-native framework that turns AI into a full-stack job application assistant. The core workflow (profile setup, job evaluation, and application drafting) is language- and country-agnostic. Portal-specific search skills are provided for the Danish market (Jobindex, Jobnet, Jobbank, Jobdanmark) as reference implementations; the architecture supports adding custom portals for any market via `/add-portal`.

**Key principles:**
- **Template-first design** — this repo is meant to be forked and personalized; upstream stays placeholders, forks get populated profiles
- **Claude-Code-native** — the entire workflow runs via Claude Code skills and commands, not external scripts or orchestration
- **Universal customization** — users add their own LaTeX templates (`/add-template`) and job-portal integrations (`/add-portal`) via in-tool workflows that auto-generate and test

## Architecture at a Glance

```
CLAUDE.md (Candidate Profile)
    ↓
.claude/skills/ (Workflow Logic)
├── job-application-assistant/ (Core skill: profile, evaluation, writing)
├── job-scraper/ (Portal search orchestration)
└── upskill/ (Skill-gap analysis)

.claude/commands/ (High-level workflows)
├── /apply (Full application: fit → draft → review → compile → ATS-check)
├── /scrape (Search portals, deduplicate, rank by fit)
├── /setup (Onboard profile from documents or interview)
├── /interview (Prep for scheduled interviews)
├── /rank (Batch-score new postings)
├── /expand (Enrich profile from GitHub, portfolio, publications)
├── /upskill (Analyze skill gaps vs. tracked jobs)
├── /add-template (Register custom CV/cover-letter templates)
├── /add-portal (Generate job-portal search skill for your market)
├── /outcome (Archive submitted applications, record results)
└── /reset (Wipe profile or documents)

.agents/skills/ (Portal Search CLIs)
├── linkedin-search/ (Public endpoints, country-agnostic)
├── freehire-search/ (REST API, tech-focused, multi-market)
└── *-search/ (Danish portals: jobindex, jobbank, jobdanmark, jobnet)

cv/ & cover_letters/ (LaTeX Templates)
├── main_example.tex (moderncv, banking style, lualatex)
└── cover_example.tex (custom cover.cls, xelatex)

templates/ (Custom templates registered via /add-template)
documents/ (Career source materials for /setup and /expand)
```

## Key Directories and Their Purposes

| Path | Purpose |
|------|---------|
| `CLAUDE.md` | Candidate profile (name, education, experience, skills, goals) — populated by `/setup` or manually edited. This is the **source of truth** for all evaluation, CV/cover-letter tailoring, and interview prep. |
| `.claude/skills/` | Markdown specs that define skill logic and data flows (what Claude does, which tools it uses, what files it reads/writes). Each skill is a multi-file package with a `SKILL.md` entry point. |
| `.claude/commands/` | High-level workflow entry points (`/apply`, `/scrape`, `/setup`, etc.) — each is a `.md` file that Claude reads and executes as an agentic workflow. |
| `.claude/settings.json` | Permission grants for tools and CLIs. Tightly scoped (read-only on documents, write only on output folders, specific bun CLI paths). |
| `.agents/skills/*/cli/` | TypeScript job-portal search CLIs. Each tool implements `search` and `detail` commands, accepts `--format json\|table\|plain`, and handles backoff on rate-limits. |
| `cv/` | LaTeX CV templates. Stock template is `moderncv` (banking style), compiled with `lualatex`. Customization via `/add-template` stores variants here. |
| `cover_letters/` | LaTeX cover-letter template (`cover.cls` + Raleway/Lato fonts), compiled with `xelatex`. |
| `templates/` | Custom CV/cover-letter templates registered via `/add-template`. Each template includes a `.template.tex` file (with `[PLACEHOLDER]` tokens) and a `.instructions.md` file (compile engine, fonts, page limits, style rules). |
| `documents/` | Career source materials: CV PDFs, LinkedIn exports, diplomas, reference letters, past applications. Used by `/setup` Path A (folder-based onboarding) and `/expand` (competency enrichment). |
| `job_scraper/` | Scraper state: `seen_jobs.json` (deduplicated job IDs), `search_queries.md` (configured search strategy). |
| `tools/` | Python utility scripts: `lint_skills.py` (CI), `security_guards.py` (CI), `convert_salary_excel.py` (optional salary tool). |
| `upskill/` | Output folder for `/upskill` reports (markdown, per run). |
| `job_search_tracker.csv` | Application tracking: company, role, URL, date applied, status, stage. Built by `/apply` and `/outcome`. |

## Common Development Tasks

### Run Tests
```bash
# Python tools (CI-equivalent):
python -m unittest discover -s tests -t . -v

# TypeScript CLI typechecks (for each tool):
cd .agents/skills/<tool>/cli
bun run typecheck
```

### Lint Skills and Commands
```bash
python tools/lint_skills.py
```

This validates:
- SKILL.md YAML frontmatter (name, description, allowed-tools)
- Command `.md` files (valid YAML, required frontmatter sections)
- `.claude/settings.json` (tool allowlist validity)
- Placeholder integrity (upstream only) — ensures template files keep `[PLACEHOLDER]` tokens

### Verify LaTeX Compiles
```bash
# CV (lualatex):
cd cv && lualatex -interaction=nonstopmode -halt-on-error main_example.tex

# Cover letter (xelatex):
cd cover_letters && xelatex -interaction=nonstopmode -halt-on-error cover_example.tex
```

### Install Job Search CLI Dependencies
```bash
# Bun (for all CLI tools):
for tool in jobbank-search jobdanmark-search jobindex-search jobnet-search linkedin-search freehire-search; do
  cd .agents/skills/$tool/cli && bun install && cd ../../../..
done
```

### Test a Portal CLI Tool
```bash
cd .agents/skills/<portal>/cli
bun run src/cli.ts search --help
bun run src/cli.ts search --query "python" --limit 5 --format json
```

## Key Files to Know

| File | Purpose | Edit When |
|------|---------|-----------|
| `CLAUDE.md` | Candidate profile + this developer guide | User runs `/setup` or edits directly; developers add guidance sections |
| `.claude/skills/job-application-assistant/01-candidate-profile.md` | Structured CV data (education, experience, skills) | `/setup` populates; manually edit for profile updates |
| `.claude/skills/job-application-assistant/04-job-evaluation.md` | Job evaluation scoring criteria | User defines during `/setup`; affects fit rankings |
| `.claude/skills/job-scraper/search-queries.md` | Search strategy (priority categories, keywords, locations) | `/setup --section search` updates; can edit manually |
| `.claude/settings.json` | Tool permissions (Read, Write, Bash, WebFetch, etc.) | Adding new tools or tightening permissions; changes trigger security checks in CI |
| `cv/main_example.tex` | Stock CV template | Rarely; changes must maintain exactly 2 pages in stock form |
| `cover_letters/cover_example.tex` | Stock cover letter template | Rarely; changes must maintain exactly 1 page in stock form |

## Understanding the `/apply` Workflow

`/apply` is the core—it takes a job posting and produces a tailored CV + cover letter. The workflow is **drafter-reviewer** with mandatory PDF compilation verification:

1. **Parse** job posting (fetch URL or accept pasted text)
2. **Evaluate fit** (score against 5 dimensions: skills, experience, culture, location, career alignment)
3. **Draft** CV + cover letter in LaTeX from templates
4. **Spawn reviewer** (fresh context agent) to research company and critique drafts
5. **Revise** based on feedback
6. **Compile & inspect** both PDFs:
   - CV: `lualatex` → visually read PDF → verify exactly 2 pages, no orphaned titles
   - Cover letter: `xelatex` → visually read PDF → verify exactly 1 page, signature fits
7. **ATS-check** (extract CV's text layer with `pdftotext`, verify contact details are literal text, keyword coverage)
8. **Present** final PDFs + verification checklist

**Critical design points:**
- All CV/cover letter claims are verified against `CLAUDE.md` — **nothing is fabricated**
- The PDF verification loop is automatic and mandatory — "looks fine in .tex" is caught by compiling and reading the actual rendered output
- When a CV overflows 2 pages, lines are cut by relevance to the posting (not just oldest first)
- The reviewer is spawned fresh so it catches missed keywords and weak framing the drafter might miss

## Security Model

- **Permissions** (`settings.json`) are tightly scoped: Read access only to profile/template/command files; Write only to output folders (`cv/`, `cover_letters/`, `job_scraper/`, `upskill/`, `documents/applications/`); CLI access only to specific bun tool paths
- **CI security guards** (`tools/security_guards.py`) block PRs that:
  - Widen `settings.json` permissions
  - Weaken `.gitignore` rules for personal data (CLAUDE.md, populated templates, etc.)
  - Add package lifecycle scripts (npm `preinstall`, `postinstall`, etc.)
- **Placeholder integrity** (upstream only) ensures template files keep `[PLACEHOLDER]` tokens so forks can safely commit their copies
- Portal CLIs with restrictive ToS (linkedin-search) carry prominent personal-use-only warnings; CI does not run live portal tests

## Testing and CI

CI runs on every PR and push to master:

| Job | What It Checks | Fails On |
|-----|----------------|----------|
| `lint` | Skills, commands, settings.json syntax | Missing required fields, invalid YAML, malformed tool references |
| `security-guards` | Permissions, gitignore, package manifests | Widened permissions, weakened data protection, lifecycle scripts |
| `python-tests` | `tests/` unittest suite | Test failures |
| `latex-smoke` | Example CV and cover letter compile | Non-zero exit, LaTeX errors, wrong page count (upstream only) |
| `cli-typecheck` | Each job-portal CLI's TypeScript | TypeScript errors |
| `dependency-review` | Upstream only; new vulnerable dependencies | High-severity CVEs (requires Dependency graph enabled) |
| `placeholder-integrity` | Upstream only; template files keep placeholders | Detected personal data in committed CLAUDE.md, templates, etc. |

**Note:** CLI tools are NOT tested live against real portals in CI (network-flaky, and linkedin-search is personal-use only). Local testing stays on-demand.

## PR Review Criteria (from CONTRIBUTING.md)

**What gets merged:**
- Universal customization features (`/add-template`, `/add-portal`)
- Robustness fixes (with failing case reproduced)
- Docs closing real gaps
- Infrastructure reducing review burden (argued from evidence)

**What gets declined:**
- Market- or country-specific skills (one country opens the door to all)
- Personal profile data (placeholders enforced by CI)
- Alternative harnesses or duplicate workflow sources
- Speculative infrastructure
- Kitchen-sink PRs (one concern per PR)

**The philosophy:** This repo is a universal template meant to be forked and adapted. Upstream stays market-agnostic and Claude-Code-native.

---

# Part II: Candidate Profile

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for [YOUR_NAME], helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Alejandro García Ripalda
- **Location:** Jerez de la Frontera, Cádiz, Spain
- **Commute constraints:** Remote or relocation to Seville or Málaga
- **Phone:** +34644724212
- **Email:** alejandrogarip@live.com
- **LinkedIn:** https://www.linkedin.com/in/alejandrogarip
- **Languages:** English (Full Professional), French (Professional Working)
- **Status:** Actively seeking opportunities (graduating June 2026)
- **LinkedIn headline:** "Junior SysAdmin | Linux/Windows Server Administration & Infrastructure"

### Education
- **Higher Level Vocational Training in Networked Computer Systems Administration** (September 2024 – June 2026) - iLERNA - Albor Croft
  - Focus: Infrastructure, DevOps, Linux/Windows administration, Docker, Terraform
- **Bachelor's Degree in Tourism, Social Sciences and Communication** (September 2010 – June 2014) - University of Cádiz

### Professional Experience
- **Junior SysAdmin** (February 2026 – June 2026) - **WATA Factory** (Jerez de la Frontera, Cádiz)
  - Deployment and management of 15+ containerized environments using Docker, standardizing development environments
  - Automation of routine tasks using Bash scripts, achieving 20% reduction in initial deployment times
  - Integration into DevOps workflows and agile methodologies
  - Advanced skills in Kubernetes deployment and GitOps (FluxCD, Bitbucket Pipelines)
  - Research and development of LLM-based intelligent agent orchestration (LangChain, LangGraph, LangSmith)
  - Full-stack development: backend components in Python, PostgreSQL, security implementation (2FA)
  - Monitoring systems using CronJobs, Grafana, and Microsoft Teams integration

- **Junior Server Support Technician** (February 2025 – June 2025) - **Servinport SL** (Seville)
  - Hardware diagnostics and critical maintenance on 45+ HP and Fujitsu enterprise servers
  - Maximized infrastructure availability and reduced downtime by 15% through preventive maintenance
  - Secure remote storage management via SSH and PuTTY
  - Production environment experience with hot-swap critical components

- **Receptionist & Team Manager** (September 2014 – September 2025) - **Tourism Sector** (Cádiz, 11 years)
  - Crisis management and real-time incident resolution
  - Team coordination and operational process optimization
  - Billing audits, budget management, and booking platform administration

### Technical Skills
- **Primary:** Linux, Windows Server, Docker, Terraform, Bash, PowerShell, Agile/Scrum, Infrastructure as Code, DevOps
- **Secondary:** Python, PostgreSQL, Kubernetes, GitHub Actions, Harness CI/CD, SSH, PuTTY
- **Emerging:** LLM orchestration (LangChain, LangGraph, LangSmith), full-stack development, cloud platforms
- **Languages:** Bash, PowerShell, SQL, JSON, YAML, Python, Dart, Kotlin
- **Databases:** SQLite, PostgreSQL
- **CI/CD & Orchestration:** GitHub Actions, Harness, FluxCD, Bitbucket Pipelines
- **Monitoring & Observability:** Grafana, CronJobs, API monitoring

### Certifications & Professional Development
- **Higher Level Vocational Training (in progress, graduating June 2026):** Networked Computer Systems Administration (ASIR)

### Awards & Recognition
- **WATA Factory Reference Letter** (June 2026) - Commendation for engineering excellence, learning ability, and technical communication
- **Servinport SL Reference Letter & Internship Completion Certification** (April 2024) - Recognition as fully qualified systems administration professional

### Behavioral Profile
- **Proactivity:** Demonstrates initiative in identifying areas for improvement in systems and workflows
- **Responsibility:** High operational discipline and adherence to quality standards in production environments
- **Learning ability:** Excellent capacity for technological assimilation and rapid skill consolidation
- **Teamwork:** Strong camaraderie, flexibility in face of change, autonomy in work
- **Communication:** Technical clarity in documentation and presentations; empathy toward colleagues and customers
- **Strengths:** Problem-solving under pressure, incident management, understanding complex technical systems, adapting to new technologies
- **Growth areas:** Expanding architectural decision-making experience, mentoring junior technicians
- **Thrives in:** Autonomous environments with trust from manager, chaotic/fast-paced settings, collaborative engineering teams, production-critical systems

### What Excites You
- Server administration and infrastructure operations
- Linux/Windows system configuration and troubleshooting
- Incident management and production support
- Infrastructure automation and efficiency improvements
- Solving complex technical problems under pressure
- 24x7 operations and managed services environments

### Target Sectors & Role Types
- **Primary focus:** Junior SysAdmin, Systems Administrator, Server Administrator, Infrastructure Support Engineer roles
- **Company types:** Any size (startup to enterprise), as long as remote or based in Seville/Málaga
- **Sectors:** Technology, infrastructure services, managed IT services, enterprise IT, hosting providers
- **Geographic scope:** Open worldwide (fully remote preferred)

### Deal-breakers
- Must be remote or allow relocation to Seville/Málaga within Spain
- Avoid pure maintenance-only roles (want development and infrastructure architecture)

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY - never skip)
Both documents MUST be compiled and visually inspected via the Read tool on the PDF output. "Looks fine in the .tex" is not acceptable - LaTeX page-break decisions are unpredictable. Iterate until these all pass:
- [ ] CV compiled with **lualatex** (pdflatex often fails on modern MiKTeX with fontawesome5 font-expansion errors). Cover letter compiled with **xelatex** (cover.cls requires fontspec).
- [ ] **CV is exactly 2 pages** - not 1, not 3
- [ ] **No orphaned `\cventry` titles** - a job/education title must never sit at the bottom of a page with its bullets spilling to the next page. Use `\needspace{5\baselineskip}` before each `\cventry` to prevent this, and `\enlargethispage{2-3\baselineskip}` to rescue a trailing section that just barely spills
- [ ] **Cover letter is exactly 1 page** - signature block must fit with the body, never overflow
- [ ] **Cover letter bullet font matches body font** - `\lettercontent{}` must not wrap `\begin{itemize}...\end{itemize}` (the command's trailing `\\` errors on `\end{itemize}`, and moving itemize outside loses the Raleway font). Standard pattern: close `\lettercontent{}`, then wrap the list in `{\raggedright\fontspec[Path = OpenFonts/fonts/raleway/]{Raleway-Medium}\fontsize{11pt}{13pt}\selectfont \begin{itemize}...\end{itemize}\par}`

### ATS & keyword verification (CV)
ATS parsers read the PDF's embedded text layer, not the rendered page. Extract it with `pdftotext -layout` and verify what a parser sees. `pdftotext` (poppler) is optional - if missing, skip the parseability items with a warning and check keyword coverage from the visual PDF read instead.
- [ ] CV text layer extracts cleanly - no `(cid:*)` markers, `�` replacement characters, or text visible in the PDF but absent from the extraction
- [ ] Email and phone appear as **literal text** in the extraction (icon-glyph noise like `MOBILE-ALT`/`Envelope` is harmless, but a contact detail carried only by an icon or hyperlink is invisible to ATS)
- [ ] Reading order of the extracted text matches the visual order (single-column stock template is safe; multi-column custom templates are where this breaks)
- [ ] Posting keywords covered or honestly absent - synonym-only matches tightened to the posting's exact term where truthfully applicable, keywords the profile genuinely supports added to experience bullets, genuine gaps left visible and **never stuffed**
