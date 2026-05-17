# Qwen Telegram - Project Structure

```
root/qwen-telegram/
├── .github/
│   └── workflows/
│       └── docker.yaml          # GitHub Actions CI/CD pipeline
├── .qwen/                        # Qwen Code configuration (ignored in git)
├── .ssh/                         # SSH keys (ignored in git)
├── .aws/                         # AWS credentials (ignored in git)
├── .env.example                  # Environment variables template
├── .gitignore                    # Files to ignore in Git
├── CHANGELOG.md                  # Version history
├── CONTRIBUTING.md               # Contribution guidelines
├── Dockerfile                    # Docker image definition
├── docker-compose.yml            # Docker Compose configuration
├── LICENSE                       # MIT License
├── README.md                     # Project documentation
├── SECURITY.md                   # Security policy
├── memory/                       # Qwen memory (ignored in git)
└── workspace/                    # User workspace (ignored in git)

```

## Quick File Overview

| File | Description |
|------|-------------|
| `Dockerfile` | Builds the Docker image with all tools |
| `docker-compose.yml` | Orchestrates container startup |
| `.env.example` | Template for environment variables |
| `.gitignore` | Prevents sensitive files from being committed |
| `README.md` | Main documentation |
| `CHANGELOG.md` | Version history and changes |
| `CONTRIBUTING.md` | How to contribute |
| `SECURITY.md` | Security guidelines |
| `LICENSE` | MIT License |
