# aiforbharatprelims

Ethical Autonomous Commerce Orchestration (EACO) - "DirectFromMakers"

## Project Overview

An AI-powered advisory system that helps small-scale producers (farmers, artisans) make informed commerce decisions through accessible channels (voice calls, SMS, WhatsApp). The system advises but never autonomously executes transactions.

## Documentation

- [Requirements](. kiro/specs/ethical-autonomous-commerce-orchestration/requirements.md) - Complete product requirements
- [Design](.kiro/specs/ethical-autonomous-commerce-orchestration/design.md) - Technical architecture and implementation details

## Key Principles

- **Ethical AI**: System advises only, never executes transactions autonomously
- **Synthetic Data**: Uses only synthetic or publicly available datasets for demo/testing
- **Accessibility**: Voice/SMS-first for connectivity-constrained regions
- **Fairness**: Built-in constraints prevent seller favoritism and ensure equitable recommendations

## Architecture

AWS-first serverless architecture with:
- Edge devices (ESP32 + GSM) for last-mile connectivity
- Multi-agent system (Signal, Insight, Governor, Health Supervisor)
- Active-active multi-region deployment
- Credibility-weighted decision engine with fairness constraints

## License

MIT
