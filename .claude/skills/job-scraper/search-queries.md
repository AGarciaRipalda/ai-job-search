# Search Queries for Job Scraper

**Candidate:** Alejandro García Ripalda | **Target:** Junior infrastructure/DevOps roles worldwide (remote preferred)

## Search Sites

**Primary (Spanish & international job boards):**
- **linkedin.com/jobs** - LinkedIn job listings (primary source; location-flexible, worldwide)
- **freehire.dev** - Tech job aggregator (REST API, multi-market, tech-focused)
- **github.com/jobs** - Software engineering roles (tech-focused, often remote)

**Secondary (company career pages via Google):**
- Direct searches for known target companies: `site:company.com careers OR jobs`

## Query Categories

Queries are grouped by priority and role type. Location scope: **Remote** or **Seville/Málaga preferred**; **worldwide open**.

### Priority 1: Junior SysAdmin / Junior DevOps Engineer

These match your strongest and most desired career direction.

```
LinkedIn: "Junior SysAdmin" OR "Junior DevOps Engineer" AND (Docker OR Kubernetes OR Terraform)
LinkedIn: "Junior Infrastructure Engineer" AND (DevOps OR automation OR Linux)
LinkedIn: "SysAdmin" AND junior AND (remote OR "work from home")
freehire.dev: --category=devops --seniority=junior --remote
```

### Priority 2: Platform Engineer / Cloud Infrastructure

Domain expertise in cloud-native infrastructure and containerization.

```
LinkedIn: "Junior Platform Engineer" OR "Associate Platform Engineer" 
LinkedIn: "Cloud Infrastructure" AND junior AND (Docker OR Kubernetes)
LinkedIn: "Infrastructure Engineer" AND (Terraform OR "Infrastructure as Code")
freehire.dev: --category=infrastructure --seniority=junior
```

### Priority 3: Full-Stack DevOps / Backend Infrastructure

Adjacent roles combining infrastructure with development.

```
LinkedIn: "Junior Full-Stack" AND (DevOps OR infrastructure)
LinkedIn: "Backend Engineer" AND (infrastructure OR DevOps OR Docker)
LinkedIn: "Python" AND (DevOps OR infrastructure) AND junior
freehire.dev: --category=backend --skills=devops,infrastructure
```

### Priority 4: Broader Technical / Infrastructure Consulting

Wider net for general infrastructure and automation roles.

```
LinkedIn: "Infrastructure" OR "Operations" AND (automation OR scripting OR Linux)
LinkedIn: "Junior" AND (DevOps OR SysAdmin OR "Systems Administrator")
freehire.dev: --category=infrastructure --remote
```

## Location Filter

**Preferred:**
- Remote (fully distributed teams)
- Seville, Andalusia, Spain (open to relocation)
- Málaga, Andalusia, Spain (open to relocation)

**Acceptable:**
- Anywhere in Spain (willing to relocate)
- Worldwide (fully remote positions)

**Avoid:**
- On-call rotation requirements (hard deal-breaker)
- Positions requiring permanent office presence without flexibility

**Note:** Open to worldwide remote positions; geographic flexibility is high as long as work arrangements are remote or allow relocation to Seville/Málaga.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Skill Keywords to Match

Primary skills to flag in job postings (high-priority match):
- Docker, containerization
- Kubernetes, k8s, orchestration
- Terraform, IaC, Infrastructure as Code
- Bash, scripting, automation
- Linux (Ubuntu, CentOS, RHEL)
- DevOps, continuous delivery, CI/CD
- GitHub Actions, GitLab CI, Harness, Jenkins

Secondary skills (moderate-priority match):
- Python (especially for infrastructure/automation)
- PostgreSQL, SQL databases
- Monitoring: Prometheus, Grafana, ELK
- AWS, Azure, GCP (any cloud platform)
- Kubernetes, container orchestration
- LLM frameworks, AI orchestration (emerging interest)

## Adapting Queries

If Alejandro specifies a focus area:
- "/scrape Kubernetes" → Priority 2 queries + custom Kubernetes-specific queries
- "/scrape cloud platforms" → Priority 2 queries + AWS/Azure/GCP-specific queries
- "/scrape Python" → Priority 3 queries + Python infrastructure focus
- "/scrape remote" → All queries scoped to remote-work positions only

## Salary Benchmark

Baseline expectation: €20,000+ annual salary. If salary lookup tool is configured, check company benchmarks for SysAdmin/DevOps roles in Spain and tech sector.
