# incident-postmortem-generator

![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript) ![License](https://img.shields.io/badge/License-MIT-green) ![Status](https://img.shields.io/badge/Status-Active-brightgreen)

Auto-drafts blameless post-mortems from PagerDuty alerts and logs.

## Overview

This tool provides a production-ready implementation focused on performance, security, and developer experience. Built with modern best practices and designed for real-world deployment.

## Features

- **High performance** — optimized for low latency and high throughput
- **Production ready** — proper error handling, logging, and observability
- **Well tested** — unit and integration tests included
- **Easy to deploy** — Docker support out of the box

## Installation

```bash
git clone https://github.com/abubakar-99/incident-postmortem-generator
cd incident-postmortem-generator
npm install
```

## Usage

```bash
npx ts-node src/index.ts
```

## Architecture

```
incident-postmortem-generator/
├── src/
│   ├── main.ts
│   ├── core/
│   └── utils/
├── tests/
├── docs/
├── Dockerfile
└── README.md
```

## Contributing

Pull requests are welcome. For major changes, please open an issue first.

## License

[MIT](LICENSE)
