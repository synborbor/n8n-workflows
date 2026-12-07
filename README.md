# n8n-workflows

![CI](https://github.com/synborbor/n8n-workflows/actions/workflows/ci.yml/badge.svg) ![License](https://img.shields.io/github/license/synborbor/n8n-workflows) ![Version](https://img.shields.io/github/v/release/synborbor/n8n-workflows)

Production-ready n8n workflows for German SME automation: Invoice→Lexoffice, Form→HubSpot, Calendar→Invoice

## Features
- Production-ready n8n workflows for German SME automation
- Pre-configured credentials for Lexoffice, DATEV, HubSpot
- CI/CD pipeline for workflow validation
- Automated release workflow with semantic versioning
- Comprehensive documentation and setup guides

## Tech Stack
`n8n` `GitHub Actions` `Node.js`

## Quick Start
```bash
# Clone the repository
git clone https://github.com/${owner}/${repo}.git
cd ${repo}

# Import workflows into n8n
# See docs/SETUP.md for detailed instructions
```

## Project Structure
```
n8n Workflows Collection/
├── workflows/           # n8n workflow JSON files
├── docs/                # Documentation
├── .github/workflows/   # CI/CD pipelines
├── tests/               # Test files
└── scripts/             # Utility scripts
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License
MIT

---

*Generated with [GitHub Repo Factory](https://github.com/your-org/github-repo-factory)*
