# RelayNet Documentation

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Documentation](https://img.shields.io/badge/Docs-relaynet.io-blue)](https://relaynet.io/docs)

> Complete documentation and technical resources for RelayNet enterprise messaging infrastructure.

## Overview

This repository contains the source for RelayNet's documentation site, architecture diagrams, API references, and technical whitepapers.

## Structure

```
.
├── docs/
│   ├── getting-started/
│   │   ├── installation.md
│   │   ├── quickstart.md
│   │   └── concepts.md
│   ├── architecture/
│   │   ├── overview.md
│   │   ├── messaging-patterns.md
│   │   ├── storage-engine.md
│   │   └── replication.md
│   ├── deployment/
│   │   ├── docker.md
│   │   ├── kubernetes.md
│   │   ├── bare-metal.md
│   │   └── cloud-providers/
│   ├── operations/
│   │   ├── monitoring.md
│   │   ├── scaling.md
│   │   ├── backup-restore.md
│   │   └── troubleshooting.md
│   ├── api/
│   │   ├── rest-api.md
│   │   ├── grpc-api.md
│   │   └── client-libraries.md
│   └── enterprise/
│       ├── security.md
│       ├── compliance.md
│       ├── performance-tuning.md
│       └── migration-guide.md
├── diagrams/
│   ├── architecture/
│   ├── sequence/
│   └── data-flow/
├── whitepapers/
│   └── distributed-messaging-at-scale.md
└── website/
    └── src/
```

## Contributing to Docs

### Quick Edit

1. Find the page you want to edit
2. Click "Edit this page" at the bottom
3. Make changes in GitHub editor
4. Submit pull request

### Local Development

```bash
# Clone repository
git clone https://github.com/RelayNetIO/relaynet-docs.git
cd relaynet-docs

# Install dependencies
npm install

# Start dev server
npm run dev

# Build
npm run build
```

### Documentation Standards

- **Tone**: Technical, authoritative, helpful
- **Audience**: Infrastructure engineers, architects, DevOps
- **Code**: All examples tested and runnable
- **Diagrams**: SVG format, dark mode compatible
- **Links**: Internal links use relative paths

## Key Documents

### Getting Started
- [Installation Guide](docs/getting-started/installation.md)
- [5-Minute Quickstart](docs/getting-started/quickstart.md)
- [Core Concepts](docs/getting-started/concepts.md)

### Architecture
- [System Overview](docs/architecture/overview.md)
- [Storage Engine Deep Dive](docs/architecture/storage-engine.md)
- [Replication Protocol](docs/architecture/replication.md)

### Deployment
- [Docker Deployment](docs/deployment/docker.md)
- [Kubernetes with Operator](docs/deployment/kubernetes.md)
- [Production Checklist](docs/deployment/production-checklist.md)

### API Reference
- [REST API](docs/api/rest-api.md)
- [gRPC API](docs/api/grpc-api.md)
- [Go Client](docs/api/client-libraries.md#go)
- [Python Client](docs/api/client-libraries.md#python)
- [Java Client](docs/api/client-libraries.md#java)

## Diagrams

All architecture diagrams are in the `diagrams/` directory:

- `architecture/` - High-level system diagrams
- `sequence/` - Request flow sequences
- `data-flow/` - Data movement diagrams

View with:
- [diagrams.net](https://app.diagrams.net/)
- Any SVG viewer
- Embedded in documentation

## Search

Documentation includes full-text search powered by Algolia:

```javascript
// Search API example
const results = await searchClient.search({
  indexName: 'relaynet-docs',
  query: 'kubernetes operator'
});
```

## Versioning

Documentation versions match software releases:

- `/docs/v1.0/` - RelayNet 1.0.x
- `/docs/v1.1/` - RelayNet 1.1.x
- `/docs/latest/` - Current stable
- `/docs/next/` - Upcoming release

## Translations

Community translations welcome:

- [中文文档](https://relaynet.io/zh/docs) (Chinese)
- [ドキュメント](https://relaynet.io/ja/docs) (Japanese)
- [Documentation](https://relaynet.io/fr/docs) (French)

See [TRANSLATING.md](TRANSLATING.md) for guidelines.

## License

Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
Code: Apache 2.0
