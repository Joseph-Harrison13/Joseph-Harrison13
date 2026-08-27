# Joseph Harrison

Cyber security graduate in the St. Louis area, moving into IT and security. I build things,
then try to break them.

Everything below I wrote on my own time. The security findings are real bugs I found in my own
production code and fixed — the writeups explain what went wrong and why the fix works.

---

### 🔐 [nexus-security](https://github.com/Joseph-Harrison13/nexus-security)
**Multi-tenant encrypted file storage.** Per-organization isolation, mandatory TOTP 2FA,
AES-256-GCM encryption at rest, malware scanning on upload. Node.js · SQLite · 100 tests.

*I audited my own code and found five vulnerabilities.* The README writes up each one: a broken
access control flaw that let any user take over a colleague's account, an SSRF in a push
endpoint, a stored XSS aimed at the highest-privilege account, HTML injection in an email, and
four dependency CVEs. **Start here if you only read one.**

### 🔎 [logsleuth](https://github.com/Joseph-Harrison13/logsleuth)
**Attack detection from web server logs.** Declarative YAML rules mapped to MITRE ATT&CK,
detecting brute force, credential stuffing, enumeration and path traversal. Python · 34 tests.

I wrote the rules by attacking my own application and catching the traffic — the test fixture is
a real recording of that attack, so a change that breaks a detection fails CI. The highest
severity rule fires only on failed logins *followed by a success*, because "someone tried" and
"someone got in" are different alerts.

### 📋 [baseline-ai-training](https://github.com/Joseph-Harrison13/baseline-ai-training)
**Workforce training platform with audit evidence.** Assign mandatory training, track completion,
export the record. Node.js · Docker · 158 tests · [live demo](https://baseline-9kvu.onrender.com)
(`demo@baseline.example` / `demo1234`).

Reporting is *derived*, never stored, so a compliance report can't drift from the underlying
records. Annual re-certification rolls forward without destroying prior cycles.

### ☁️ [baseline-infra](https://github.com/Joseph-Harrison13/baseline-infra)
**AWS infrastructure as code** for the above — VPC, EC2, encrypted EBS, least-privilege IAM,
secrets in SSM. Terraform, CI-validated and tfsec-scanned.

Not applied to a live account, and the README says so up front. Requires IMDSv2 so an
application SSRF can't reach instance credentials, and keeps secret values out of Terraform
state entirely.

### 🛡️ [posturecheck](https://github.com/Joseph-Harrison13/posturecheck)
**Domain security posture scanner.** Grades TLS, security headers, cookie flags and SPF/DMARC,
returning a letter grade and a specific fix per finding. Python · 35 tests.

---

**Working with:** Python · JavaScript/Node.js · SQL · Bash · Terraform · Docker · Linux · Git

**Learning next:** SIEM tooling and detection engineering, Windows/Active Directory, and
CompTIA Security+.

📫 harrisonjj13@gmail.com
