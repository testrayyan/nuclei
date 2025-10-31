# Nuclei Advanced Vulnerability Template Repository

## Short Description
A curated collection of high-fidelity nuclei templates engineered to help security researchers and penetration testers quickly identify common and emerging web vulnerabilities.

## Features
- **Broad coverage of vulnerability classes:** Organized templates for CVEs, misconfigurations, exposures, and web application weaknesses.
- **Operationally ready:** Streamlined structure for seamless integration with existing nuclei workflows and CI/CD pipelines.
- **Researcher-focused metadata:** Each template emphasizes reproducibility with precise severity ratings, references, and tags.
- **Quality assured:** Templates follow nuclei best practices, ensuring reliable detections and minimized false positives.

## Prerequisites
- **nuclei** version 3.0.0 or later (installed via [ProjectDiscovery](https://github.com/projectdiscovery/nuclei#installation))
- **git** version 2.30 or later for cloning and updating the repository
- Optional: A modern shell environment (bash, zsh, or PowerShell) for executing nuclei commands

## Installation/Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-org/nuclei-advanced-template-repo.git
   cd nuclei-advanced-template-repo
   ```
2. **Integrate templates with nuclei:**
   - Copy or symlink the repository directory into your nuclei templates path (default is `~/.config/nuclei/templates`).
   - Alternatively, reference the repository path directly when running nuclei using the `-templates` flag.

## Usage Examples
- **Run nuclei against a target using a specific template path:**
  ```bash
  nuclei -u https://target.example.com -t templates/http/cves/CVE-2024-1234.yaml
  ```
- **Execute templates filtered by tags to focus on a vulnerability class:**
  ```bash
  nuclei -l targets.txt -tags exposure,misc -t templates/exposures/
  ```
- **Perform a quiet scan with rate limiting and detailed output:**
  ```bash
  nuclei -u https://api.target.example -t workflows/high-risk.yaml -silent -rate-limit 50 -o reports/api-high-risk.txt
  ```

## Template Structure Overview
- **`templates/http/`** – HTTP templates categorized by protocol-specific checks, including subdirectories for CVEs, misconfigurations, and exposures.
- **`templates/dns/`** – DNS-focused detections for subdomain takeovers and DNS misconfigurations.
- **`templates/workflows/`** – Workflow YAML files that chain multiple templates into tiered assessments.
- **`templates/ssl/`** – Templates targeting TLS/SSL configuration weaknesses.
- **Metadata standards:** Each template includes a descriptive `id`, `info` block (with `name`, `author`, `severity`, `tags`, `description`, and references), and actionable `requests` sections.

## Contributing Guidelines
- **Follow nuclei YAML schema:** Use valid nuclei v3 schema fields, ensuring each template includes `id`, `info`, `severity`, `tags`, and at least one actionable `request` or `workflow` step.
- **Adopt consistent naming:** Name files using lowercase hyphenated identifiers (e.g., `cve-2024-1234.yaml`) and place them in the directory representing the vulnerability class.
- **Provide context-rich metadata:** Include references (CVE, vendor advisories, blog posts) and a concise description outlining detection logic and impact.
- **Validate before submitting:** Test templates locally with nuclei, verify they produce deterministic results, and lint YAML for formatting compliance.
- **Submit via pull request:** Describe the vulnerability, affected software, test methodology, and attach relevant output for maintainers to review.

## License
This repository is licensed under the **MIT License**.

## Contact/Support
For questions, feedback, or to report issues, please open a ticket via the repository's [Issues](../../issues) tab.
