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

### Priority 1: Junior SysAdmin / Systems Administrator

These match your strongest and most desired career direction.

```
LinkedIn: "Junior SysAdmin" OR "Systems Administrator" AND (Linux OR Windows OR "Server Administration")
LinkedIn: "Junior Systems Administrator" AND (remote OR "work from home")
LinkedIn: "SysAdmin" AND junior AND (Linux OR Windows)
freehire.dev: --category=infrastructure --seniority=junior --remote
freehire.dev: --category=sysadmin --seniority=junior
```

### Priority 2: Infrastructure Support / Server Administration

Hands-on server and infrastructure management roles.

```
LinkedIn: "Infrastructure Support" OR "Server Administrator" AND junior AND (Linux OR Windows)
LinkedIn: "IT Systems Administrator" AND junior AND (remote OR support)
LinkedIn: "IT Support" OR "Technical Support" AND (infrastructure OR servers) AND junior
freehire.dev: --category=infrastructure --seniority=junior --remote
```

### Priority 3: Managed Services / 24x7 Operations

Support and operations roles in managed services and 24x7 environments.

```
LinkedIn: "Managed Services" OR "24x7" OR "Operations Engineer" AND junior AND (Linux OR Windows OR infrastructure)
LinkedIn: "Network Administrator" OR "Systems Support" AND junior AND (remote OR "work from home")
LinkedIn: "System Engineer" AND junior AND (remote OR "work from home") AND (production OR support)
freehire.dev: --category=infrastructure --skills=monitoring,support
```

### Priority 4: Broader Technical / IT Administration

Wider net for general IT infrastructure and administration roles.

```
LinkedIn: "Linux Administrator" OR "Windows Administrator" AND (junior OR entry-level)
LinkedIn: "IT Administrator" AND (remote OR "work from home")
LinkedIn: "Helpdesk" OR "Technical Support" AND (infrastructure OR systems)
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

**Acceptable:**
- On-call rotations for 24x7 managed services (now open to consideration)
- Permanent office presence if relocation to Seville/Málaga is included

**Note:** Open to worldwide remote positions; geographic flexibility is high as long as work arrangements are remote or allow relocation to Seville/Málaga.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Skill Keywords to Match

Primary skills to flag in job postings (high-priority match):
- Linux (Ubuntu, CentOS, RHEL), Windows Server
- Bash, PowerShell, scripting, automation
- System administration, server management
- Active Directory, Group Policy (Windows)
- SSH, remote administration, troubleshooting
- Incident management, on-call support
- Monitoring: Grafana, Prometheus, CloudWatch

Secondary skills (moderate-priority match):
- Docker, containerization basics
- Networking concepts, TCP/IP
- Cloud platforms (AWS, Azure, GCP) basics
- Database administration (PostgreSQL, MySQL)
- Backup/recovery, disaster recovery
- Ticketing systems, documentation

## Adapting Queries

If Alejandro specifies a focus area:
- "/scrape Linux" → Priority 1 queries + Linux system administration focus
- "/scrape Windows" → Priority 1 queries + Windows Server/Active Directory focus
- "/scrape managed services" → Priority 3 queries + MSP/24x7 operations focus
- "/scrape remote" → All queries scoped to remote-work positions only

## Salary Benchmark

Baseline expectation: €20,000+ annual salary. If salary lookup tool is configured, check company benchmarks for SysAdmin/DevOps roles in Spain and tech sector.
