# requirements.md

## Project overview

> "The system optimizes for market health rather than individual profit."

> "AI proposes. Humans decide."

> "Unbounded optimization can distort markets; the Governor enforces bounded decision-making." 

**Ethical Autonomous Commerce Orchestration (EACO)** — "DirectFromMakers" is an AI-powered advisory system for small-scale producers in rural India. It analyzes market signals (weather, mandi prices, transport) and proposes interventions via SMS/voice. The system advises only—never executes transactions.

**Problem**: Farmers lack timely market intelligence, leading to revenue loss through poor timing and unfavorable pricing.

**Objectives**:
- Preserve 15-20% producer revenue through timely alerts
- Deliver alerts within 30 minutes of critical events
- Maintain strict ethical boundaries: advise only, never execute
- Demonstrate fairness: no seller receives >20% of recommendations

## Scope

### In-scope (MVP)
- Multi-source ingestion (IMD weather, mandi prices, transport)
- Credibility-weighted decision engine
- Governor Agent with fairness constraints
- Health Supervisor with circuit breaker
- SMS/voice delivery via Amazon Connect or SNS
- Human approval for high-impact interventions
- Audit logging
- Synthetic data demo

### Out-of-scope
- Autonomous transaction execution
- Payment processing
- Legal/medical advice
- Credit scoring
- Real PII (synthetic data only)
- Multi-language beyond English/Hindi

## Stakeholders & personas

### Farmer
- ID: F-{region}-{seq}
- Phone: Feature phone (60%), basic smartphone (30%)
- Connectivity: SMS-first, intermittent GSM
- Interaction: Voice/SMS in local language

### Seller/Artisan
- ID: S-{region}-{seq}
- Phone: Basic smartphone
- Product: Handicrafts, processed foods

### Admin/Regulator
- Access: Web dashboard
- Role: Monitor fairness, audit trail

### Operator
- Access: AWS console, CloudWatch
- Role: System health, deployments

## Key assumptions

- 40% users in low-connectivity zones; SMS/voice most reliable
- IMD/Mausam alerts available with <30 min lag
- Synthetic/public data only for MVP
- Single-region deployment suitable for pilot-scale usage
- Human approval latency: 5-15 minutes acceptable

## Functional requirements

**FR-1**: Ingest IMD weather alerts (credibility 0.95)

**FR-2**: Ingest mandi prices from state portals (credibility 0.85)

**FR-3**: Ingest transport disruptions (credibility 0.80)

**FR-4**: Ingest social anomaly signals (credibility 0.45, low-trust)

**FR-5**: Normalize events to common schema, publish to EventBridge

**FR-6**: Compute NecessityScore: `Impact × Urgency × Credibility × (1 − FairnessPenalty)`

**FR-7**: Classify scores: Low (<0.3), Medium (0.3-0.6), High (>0.6)

**FR-8**: Governor gates High-band proposals: check opt-in, fairness, policy

**FR-9**: Reject if seller exposure >20% or price deviation >15%

**FR-10**: Log all decisions to S3 + CloudWatch (immutable)

**FR-11**: Health Supervisor monitors lag, triggers circuit breaker if >10% failures

**FR-12**: Detect model drift (KL divergence >0.15)

**FR-13**: Deliver via Amazon Connect (voice) or SNS (SMS)

**FR-14**: Human approval for NecessityScore >0.75 and Impact classified High

**FR-15**: User opt-out via SMS ("STOP") or voice menu

**FR-16**: Maintain state in DynamoDB: profile, preferences, history

**FR-17**: Expose audit API for regulators

**FR-18**: Transparency notice: "This is advisory. You decide. We do not execute trades."

## Non-functional requirements

**NFR-1**: Governor availability: 95% (pilot-scale)

**NFR-2**: Weather alert latency: <30 min (p95)

**NFR-3**: Price alert latency: <2 hours (p95)

**NFR-4**: Throughput: 5,000 events/hour

**NFR-5**: Retention: 30 days hot (S3), 1 year archive

**NFR-6**: Encryption: at rest (KMS), in transit (TLS 1.2+)

**NFR-7**: Cost target: <₹30,000/month for 1,000 users

## Data & integrations

### Sources

**Tier 1 (0.92-0.95)**:
- IMD structured alerts
- Mausam mobile alerts

**Tier 2 (0.80-0.85)**:
- Agmarknet mandi prices
- NHAI transport disruptions

**Tier 4 (0.40-0.50)**:
- Aggregated social signals (low-trust, supplementary)

### Data model

| Event | Fields |
|-------|--------|
| weather_alert | type, source, severity, region, coordinates, time |
| price_event | commodity, market, price, unit, timestamp, trend |
| transport_disruption | route, severity, time, affected_regions |
| intervention_proposal | proposal_id, user_id, action, necessity_score, evidence |

### Data policy

**Synthetic data only** for MVP. No real PII. Mandi prices from public portals. Weather from IMD (public domain).

## Governance & ethics

### Governor rules

**CAN**:
- Compute NecessityScore
- Propose interventions
- Gate through fairness checks
- Log decisions
- Defer to humans

**CANNOT**:
- Execute transactions
- Override opt-out
- Approve fairness violations without human review
- Modify accounts
- Generate contracts

### Health Supervisor

- Monitor lag, latency, throughput
- Detect drift (KL divergence)
- Trigger circuit breaker
- Alert operators
- Auto-recovery after cooldown

### Circuit breaker

**Activate if**:
- Lag >5 min for >10 events
- Rejection rate >30%
- Drift detected
- Manual trigger

**Behavior**:
- Halt interventions
- Queue for review
- Alert operators
- Auto-recover after 5 min

### Fairness metrics

**Seller Exposure**: % interventions per seller (threshold <20%)

**Diversity Index**: unique sellers / total interventions (target >0.6)

**Price Deviation Guard**: Reject if >15% from median without justification

**FairnessPenalty**:
```
SellerExposure = interventions_for_seller / total_30d
DiversityIndex = unique_sellers / total_30d
FairnessPenalty = max(0, (SellerExposure - 0.20) * 2) + max(0, (0.60 - DiversityIndex) * 0.5)
```

### When the System Must Stay Silent

- Low credibility (<0.70)
- Conflicting high-tier signals
- Fairness risk detected
- Anomaly flagged
- Insufficient data
- User opted out

### What this is NOT

- Autonomous trading platform
- Financial advisor
- Legal service
- Medical advisor
- Credit bureau
- Guaranteed profit system
- Real-time trading system

## Acceptance criteria

### FR-6: NecessityScore
**Input**: Impact=0.9, Urgency=0.8, Credibility=0.95, FairnessPenalty=0.05  
**Output**: 0.9 × 0.8 × 0.95 × 0.95 = 0.649

### FR-8: Fairness gating
**Input**: Seller-X at 22% exposure  
**Output**: Rejected, "fairness_violation"

### FR-13: Intervention delivery
**Input**: Approved proposal, phone=+91-9876543210  
**Output**: Amazon Connect call initiated, TTS in Hindi

## What We Will Actually Demo

- Inject synthetic IMD flood alert
- Credibility evaluated (tier 1, 0.95)
- NecessityScore computed (0.82)
- Governor approves
- Fairness check passes
- Recommendation issued via SMS
- Decision logged to S3

## MVP features

1. Multi-source ingestion (IMD, mandi, transport)
2. Credibility-weighted decision engine
3. Governor with fairness constraints
4. Health Supervisor with circuit breaker
5. SMS/voice delivery
6. Human approval flow
7. Audit logging
8. Synthetic data demo

## Risks & mitigation

| Risk | Mitigation |
|------|------------|
| IMD API unavailable | Cache alerts, fallback to Mausam |
| Low adoption | Transparency, opt-out ease, demos |
| Fairness gaming | Price deviation guard, audits |
| Cost overruns | Rate limiting, SMS fallback, alarms |
| Model drift | Health Supervisor, quarterly updates |

## Compliance & limitations

**Data**: Synthetic/public only. No real PII.

**Caveats**:
- Advisory only, not financial/legal advice
- Mandi prices may lag 2-12 hours
- SMS delivery depends on GSM availability
- Fairness metrics are heuristic-based
