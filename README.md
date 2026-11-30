
# 🛡️ AEGIS//AI

### Automated Web Security Posture Assessment Platform

> **See your security posture. Identify your weaknesses. Strengthen your defense.**

AEGIS//AI is an automated, non-destructive web security posture assessment platform that evaluates the externally observable security configuration of web applications and servers.

It performs real-time assessments across six security modules, identifies potential security misconfigurations, calculates a security score, and generates an evidence-based audit report with actionable remediation recommendations.

Designed with a mission-control interface, AEGIS//AI transforms complex security observations into clear, structured security intelligence.

---

## ✨ Key Features

- **Automated Security Assessment** — Evaluates externally exposed security configurations through six assessment modules.
- **Real-Time Scanning** — Streams scan progress, module status, findings, and logs using Server-Sent Events (SSE).
- **Security Scoring** — Calculates a security score out of 100 and assigns an overall letter grade from A to F.
- **Analyst Briefing** — Generates a rule-based executive summary, threat-level assessment, remediation priorities, and security roadmap.
- **Detailed Vulnerability Findings** — Displays severity, descriptions, affected assets, evidence, and remediation guidance.
- **Network Port Assessment** — Checks the reachability of 17 commonly used TCP ports.
- **Security Audit Reports** — Provides detailed reports with findings, security metrics, and graphical summaries.
- **PDF & JSON Export** — Supports printable PDF reports and structured JSON downloads.
- **Scan History** — Maintains an archive of previous assessments with search and grade filters.
- **Operations Dashboard** — Displays overall security posture, recent scans, critical findings, and vulnerability breakdowns.
- **Consent-Based Scanning** — Requires authorization confirmation before executing an assessment.

---

## 🔍 Six Security Assessment Modules

AEGIS//AI evaluates six important areas of external web security.

### 1. Network Reconnaissance & Protocol Analysis

- Tracks HTTP to HTTPS redirection chains.
- Identifies the final destination and response status.
- Detects server banner and technology disclosures.
- Examines publicly accessible `robots.txt`.

### 2. HTTP Security Headers & Cookies

- Evaluates Content-Security-Policy (CSP).
- Checks HTTP Strict Transport Security (HSTS).
- Inspects X-Frame-Options.
- Checks X-Content-Type-Options.
- Evaluates Referrer-Policy and Permissions-Policy.
- Inspects cookie security attributes:
  - `Secure`
  - `HttpOnly`
  - `SameSite`

### 3. TLS / SSL Cryptographic Analysis

- Performs TLS handshake inspection.
- Examines X.509 certificate information.
- Checks certificate validity and expiration.
- Verifies certificate trust authorization.
- Detects deprecated TLS 1.0 and TLS 1.1 protocols.

### 4. DNS Policy & Spoofing Resilience

- Checks SPF records.
- Evaluates DMARC policies.
- Inspects MX records.
- Identifies authoritative NS records.

### 5. Sensitive File Exposure Detection

Performs non-destructive GET requests to check for commonly exposed files and directories:

| Path | Purpose |
|---|---|
| `/.env` | Environment configuration exposure |
| `/.git/HEAD` | Git repository exposure |
| `/.DS_Store` | Directory metadata exposure |
| `/.well-known/security.txt` | Security contact and disclosure policy |

### 6. Network Port Assessment

Performs TCP connection checks across 17 standard ports to identify externally reachable services.

| Port | Service |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3306 | MySQL |
| 3389 | RDP |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | HTTP Alternate |
| 8443 | HTTPS Alternate |
| 27017 | MongoDB |

---

## 📊 Security Scoring & Grading

AEGIS//AI uses a severity-weighted scoring algorithm to calculate the overall security posture.

### Severity-Based Deductions

| Finding Severity | Score Deduction |
|---|---:|
| Critical | -18 |
| High | -8 |
| Medium | -3 |
| Low | -1 |
| Informational | 0 |

Category-based deduction caps prevent excessive penalties from multiple findings within the same assessment category.

### Grade Classification

| Score | Grade |
|---:|:---:|
| 85–100 | A |
| 70–84 | B |
| 55–69 | C |
| 40–54 | D |
| 0–39 | F |

### Scoring Formula

```text
Final Score = max(0, 100 - Total Capped Deductions)
```

The final score is converted into a corresponding security grade.

---

## 🧠 Analyst Briefing Engine

AEGIS//AI includes a rule-based analyst briefing engine that converts scan findings into structured security intelligence.

It generates:

- Executive security summary
- Overall threat-level classification
- Top remediation priorities
- Three-stage remediation roadmap

### Remediation Roadmap

| Stage | Focus |
|---|---|
| Immediate Containment | Address critical and high-priority findings |
| Defense-in-Depth Hardening | Strengthen security configurations and protective controls |
| Perimeter Verification | Reassess the externally observable security posture |

The briefing is generated using predefined security rules and the actual assessment findings rather than an external LLM integration.

---

## 🏗️ System Architecture

```text
                    USER / TARGET DOMAIN
                            |
                            v
                    AEGIS//AI INTERFACE
                            |
                            v
                    CONSENT VALIDATION
                            |
                            v
                    SCAN API (/api/scan)
                            |
                            v
                  REAL-TIME SCAN ENGINE
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
      RECON &          HEADERS &           TLS /
     PROTOCOL           COOKIES            SSL
          |                 |                 |
          +-----------------+-----------------+
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
         DNS            SENSITIVE             PORT
                         FILES              CHECKS
          |                 |                 |
          +-----------------+-----------------+
                            |
                            v
                  FINDINGS AGGREGATION
                            |
                            v
                 SCORING & GRADING ENGINE
                            |
                            v
                 ANALYST BRIEFING ENGINE
                            |
              +-------------+-------------+
              |             |             |
              v             v             v
          DASHBOARD      REPORTS      SCAN HISTORY
                            |
                            v
                    JSON / PDF EXPORT
```

---

## 🔄 Data Flow

1. The user submits a target domain and confirms authorization.
2. The scan API validates the hostname and consent.
3. Six security assessment modules execute against the target.
4. Scan events and findings are streamed to the frontend through SSE.
5. Findings are aggregated and processed by the scoring engine.
6. The analyst briefing engine generates security insights and recommendations.
7. The completed assessment is stored in the local JSON ledger.
8. Results are presented through the dashboard and detailed reports.

---

## 💻 Technology Stack

| Technology | Implementation |
|---|---|
| Next.js 16 | Full-stack application framework |
| React 19 | Component-based user interface |
| TypeScript | Type-safe application development |
| Tailwind CSS v4 | Styling and design system |
| Node.js | Backend scanning and networking |
| Framer Motion | UI animations and transitions |
| Recharts | Data visualization |
| Node.js HTTP / HTTPS | HTTP protocol and response analysis |
| Node.js TLS | TLS handshake and certificate inspection |
| Node.js DNS Promises | DNS record resolution |
| Node.js Net | TCP port connectivity checks |
| Server-Sent Events | Real-time scan communication |
| Web Audio API | Interactive auditory telemetry |
| JSON | Local scan persistence and data export |
| Browser Print | PDF report generation |

---

## 📁 Project Structure

```text
aegis-ai/
│
├── data/
│   └── scans.json
│
├── public/
│   └── fonts/
│
├── src/
│   ├── app/
│   │   ├── about/
│   │   ├── api/
│   │   │   ├── scan/
│   │   │   │   └── route.ts
│   │   │   └── scans/
│   │   │       └── route.ts
│   │   ├── dashboard/
│   │   ├── reports/
│   │   ├── scan/
│   │   ├── scan-history/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── landing/
│   │   ├── report/
│   │   └── ui/
│   │
│   ├── lib/
│   │   ├── checks/
│   │   │   ├── recon.ts
│   │   │   ├── headers.ts
│   │   │   ├── tls.ts
│   │   │   ├── dns.ts
│   │   │   ├── files.ts
│   │   │   └── ports.ts
│   │   │
│   │   ├── scoring.ts
│   │   └── storage.ts
│   │
│   └── types/
│       └── scan.ts
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/scan?target=DOMAIN&consent=true` | Initiates an authorized security scan and streams results through SSE. |
| GET | `/api/scans` | Retrieves stored scan history. |
| GET | `/api/scans?id=SCAN_ID` | Retrieves a particular scan report. |
| DELETE | `/api/scans?id=SCAN_ID` | Deletes a stored scan record. |

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd aegis-ai
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Open the Application

Visit:

[http://localhost:3000](http://localhost:3000)

---

## 📜 Available Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run start` | Starts the production server |
| `npm run lint` | Runs ESLint checks |

---

## 🎨 Interface & Design

AEGIS//AI follows a **Brutalist Mission-Control Design System**, combining a dark interface with technical visual elements.

The interface includes:

- Interactive landing page with animated elements.
- Live scanning cockpit with radar-style visualization.
- Real-time terminal logs and module status indicators.
- Security report interface with grade visualization.
- Operations dashboard with security metrics.
- Interactive scan history and report library.
- Auditory telemetry with an audio toggle.

---

## 🔐 Security & Ethical Usage

AEGIS//AI is intended for authorized, non-destructive external security assessments.

- Only scan domains and systems you own or have explicit permission to assess.
- Scanning involves HTTP requests and TCP connection probes to the target.
- The platform does not aim to exploit vulnerabilities or modify target systems.
- Open ports and exposed configurations should be interpreted in their operational context.
- Results represent externally observable security indicators, not a guarantee that a system is secure.

> **Important:** AEGIS//AI is an assessment and security-awareness tool, not a replacement for a comprehensive penetration test or professional security audit.

---

## 📌 Current Implementation Notes

- Scan history is maintained in a local JSON file (`data/scans.json`).
- The application retains a maximum of 50 scan records.
- The local JSON storage approach is intended for the current application setup; production deployment across multiple server instances would require persistent shared storage.
- Analyst briefings use rule-based logic rather than a connected generative AI model.
- Assessment results depend on target accessibility, network conditions, and externally observable responses.

---

## 📋 Project Information

| Attribute | Details |
|---|---|
| Project | AEGIS//AI |
| Domain | Cybersecurity |
| Focus | Web Security Posture Assessment |
| Architecture | Full-Stack Web Application |
| Assessment Type | Automated External Security Assessment |

---

<div align="center">

# 🛡️ AEGIS//AI

### Turning Security Signals into Actionable Intelligence.

**ASSESS • ANALYZE • STRENGTHEN**

</div>

