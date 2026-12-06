# Repository Maintenance Guidelines (`sigmaBaraa`)

## 1. Visual Identity & Professional Title

- **Design Direction:** Modern Professional (75%) + Cyber Terminal (25%).
- **Approved Palette:** Dark navy/charcoal (`#0a101a`, `#0f172a`, `#131e30`), slate blue (`#8eaecb`, `#233248`), cyan (`#38bdf8`), and subtle terminal green (`#4ade80`).
- **Official Professional Title:** Always use **Cybersecurity Professional** across `README.md`, `assets/banner.svg` (including `<title>`, `<desc>`, and `aria-label`), image `alt` text, and profile metadata.
- **Technical Focus Areas:** Keep **Security Engineering** strictly as a technical focus area/skill domain, not as a claimed job title.
- **Avoid:** Badge walls, excessive emojis, animated typing/snake/matrix graphics, external tracking counters, and third-party image dependencies.

## 2. Content Updates & Design Consistency

- **Factual Accuracy:** Ground all education, experience, projects, certifications, and rankings in verified authoritative sources (resume and live public repositories). Never invent metrics, job titles, graduation status, or unverified URLs.
- **Projects & Links:** Only add clickable links for verified public repositories or live sites. For projects without a public repository, display the project name and factual description without broken links or prominent "private/pending" status tags.
- **CV / Portfolio Separation:** Keep `https://baraaghurab.me` clearly distinguished as the personal portfolio website and `sigmaBaraa/cybersecurity-portfolio` as the dedicated technical investigations and case-studies repository.
- **Theme & Mobile Compatibility:** Keep `assets/banner.svg` as a pure static, self-contained SVG (`viewBox="0 0 1200 320"`, zero `<script>` or `<foreignObject>`), and use standard GitHub Flavored Markdown so the profile renders cleanly across GitHub Light, Dark, and mobile viewports.

## 3. Git Workflow & Safe Synchronization

- **Privacy-Safe Commit Identity:** Keep repo-local Git identity configured to the GitHub noreply email (`Al-Baraa Ghurab <220933600+sigmaBaraa@users.noreply.github.com>`). Never commit using personal email addresses.
- **Safe Remote Sync:** Always run `git fetch origin` and check `git status` before pushing. Pull/rebase remote changes cleanly; never force-push or rewrite published commit history without explicit user approval.

## 4. Pre-Publish Security, License & Quality Checks

- **Secret & PII Scanning:** Run `gitleaks dir . --no-banner --redact` and `gitleaks git . --no-banner --redact` before every push. Confirm no API keys, `.env` files, personal phone numbers, or personal email addresses are present.
- **SVG & Link Validation:** Validate `assets/banner.svg` as well-formed XML, verify all relative paths and external URLs, and preserve copyright notices in `LICENSE` and `ATTRIBUTION.md`.
- **Approval Gate:** Never change repository visibility, delete repositories, or publish private/confidential materials without explicit approval.
