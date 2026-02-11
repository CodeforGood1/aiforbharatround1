# design.md

> "The system optimizes for market health rather than individual profit."

> "AI proposes. Humans decide."

> "Unbounded optimization can distort markets; the Governor enforces bounded decision-making." 

## High-level architecture

Single-region AWS deployment. Event-driven, serverless. Signal ingestion → Credibility scoring → Insight analysis → Governor gating → Intervention delivery.

```mermaid
graph TB
    subgraph "Signal Layer"
        IMD[IMD API]
        Mandi[Mandi APIs]
        Transport[Transport APIs]
    end
    
    subgraph "AWS Cloud - ap-south-1"
        EB[EventBridge]
        Cred[Credibility Engine<br/>Lambda]
        Insight[insight engine<br/>Lambda]
        Gov[Governor<br/>Lambda]
        Health[Health Supervisor<br/>Lambda]
        DDB[(DynamoDB)]
        S3[S3 Audit Logs]
        Connect[Amazon Connect]
        SNS[SNS/SMS]
    end
    
    IMD --> EB
    Mandi --> EB
    Transport --> EB
    
    EB --> Cred
    Cred --> Insight
    Insight --> Gov
    Gov --> Health
    Gov --> DDB
    Gov --> S3
    Gov --> Connect
    Gov --> SNS
    
    Health -.Circuit Breaker.-> Gov
```

## Component descriptions

### Credibility Engine (Lambda)
Assigns source credibility tier. IMD=0.95, Mandi=0.85, Transport=0.80, Social=0.45. Filters low-quality signals.

### insight engine (Lambda)
Computes NecessityScore from market disruption signals. Formula: `Impact × Urgency × Credibility × (1 − FairnessPenalty)`. Classifies into Low/Medium/High bands.

### Governor (Lambda)
Gates High-band proposals. Checks opt-in, fairness (seller exposure, diversity), policy. Defers high-impact to human approval. Logs all decisions. The system operates under bounded autonomy enforced by the Governor.

### Health Supervisor (Lambda)
Monitors pipeline lag, error rates, model drift. Triggers circuit breaker if anomalies detected. Auto-recovery after cooldown.

### DynamoDB
Stores user profiles, intervention history, fairness metrics. Single table design with GSI for queries.

### S3
Append-only audit logs. Raw events, decisions, evidence trails. Lifecycle to Glacier after 90 days.

### EventBridge
Event bus for signal ingestion. Routes to Credibility Engine. Decouples sources from processing.

### Amazon Connect OR SNS
Intervention delivery. Connect for voice (TTS in Hindi), SNS for SMS. Choose based on user preference.

## Event flow

```mermaid
sequenceDiagram
    participant IMD
    participant EB as EventBridge
    participant Cred as Credibility
    participant Insight
    participant Gov as Governor
    participant Human
    participant User
    
    IMD->>EB: Flood alert
    EB->>Cred: Route event
    Cred->>Insight: Credibility=0.95
    Insight->>Insight: NecessityScore=0.82
    Insight->>Gov: High-band proposal
    Gov->>Gov: Check fairness
    Gov->>Human: Defer (high-impact)
    Human->>Gov: Approve
    Gov->>User: SMS alert
    Gov->>S3: Log decision
```

## Decision engine

### NecessityScore

```
NecessityScore = Impact × Urgency × Credibility × (1 − FairnessPenalty)

Impact (0-1): Market disruption severity
  - Flood/cyclone: 0.9
  - Price spike >10%: 0.8
  - Transport strike: 0.7

Urgency (0-1): Time sensitivity
  - <6 hours: 0.9
  - 6-24 hours: 0.7
  - 1-3 days: 0.5

Credibility: Source tier (0.45-0.95)

FairnessPenalty: Computed from 30-day history
```

### Credibility tiers

| Tier | Source | Score |
|------|--------|-------|
| 1 | IMD, Mausam | 0.95 |
| 2 | Mandi, Transport | 0.85 |
| 4 | Social (aggregated) | 0.45 |

### Thresholds

- Low (<0.3): No action
- Medium (0.3-0.6): Dashboard only
- High (>0.6): Intervention eligible
- Human approval (>0.8): Defer to operator

## Governor pseudo-code

```python
def evaluate_proposal(proposal):
    # Check opt-in
    user = get_user(proposal.user_id)
    if not user.opted_in:
        return reject("user_opted_out")
    
    # Fairness
    history = get_history_30d(user.user_id)
    seller_exposure = calc_exposure(history, proposal.seller)
    if seller_exposure > 0.20:
        return defer("fairness_violation")
    
    # Price deviation
    if proposal.type == "price":
        median = get_median_price(proposal.commodity)
        if abs(proposal.price - median) / median > 0.15:
            return reject("price_deviation")
    
    # High-impact
    if proposal.necessity_score > 0.75 and proposal.impact_category == "HIGH":
        return defer("human_approval_required")
    
    # Approve
    log_decision(proposal, "approved")
    return approve(proposal)
```

## Health Supervisor pseudo-code

```python
def monitor():
    while True:
        # Check lag
        lag = get_pipeline_lag()
        if lag > 300:  # 5 min
            trigger_circuit_breaker("lag_exceeded")
        
        # Check error rate
        errors = get_error_rate()
        if errors > 0.10:
            trigger_circuit_breaker("high_errors")
        
        # Check drift
        drift = calc_kl_divergence(recent_scores, baseline)
        if drift > 0.15:
            trigger_circuit_breaker("model_drift")
        
        # Auto-recover
        if circuit_active and cooldown_elapsed():
            if metrics_normalized():
                deactivate_circuit_breaker()
        
        sleep(60)
```

## When the System Must Stay Silent

- Credibility <0.70
- Conflicting tier-1 signals
- Seller exposure >20%
- Anomaly detected
- Insufficient data
- User opted out

## API contracts

### POST /events
```json
{
  "type": "weather_alert",
  "source": "IMD",
  "payload": {
    "severity": "high",
    "region": "Punjab-Ludhiana",
    "coordinates": [30.9, 75.8]
  }
}
```

### POST /interventions
```json
{
  "proposal_id": "INT-001",
  "user_id": "F-Punjab-1234",
  "action": "delay_harvest_3days",
  "necessity_score": 0.82,
  "evidence": ["WA-001", "PE-045"]
}
```

### POST /approvals/{id}/decide
```json
{
  "decision": "approve",
  "operator_id": "O-001",
  "reason": "High-impact weather, user in zone"
}
```

## Data models

### DynamoDB schema

**users** table:
```json
{
  "PK": "USER#F-Punjab-1234",
  "SK": "PROFILE",
  "phone": "+91-9876543210",
  "region": "Punjab-Ludhiana",
  "opted_in": true,
  "preferred_channel": "sms"
}
```

**interventions** table:
```json
{
  "PK": "USER#F-Punjab-1234",
  "SK": "INT#2026-02-11T10:15Z",
  "proposal_id": "INT-001",
  "necessity_score": 0.82,
  "decision": "approved",
  "seller": "S-Punjab-5678"
}
```

## Storage & retention

| Data | Hot | Archive | Delete |
|------|-----|---------|--------|
| Events | 7d (DDB) | 30d (S3) | 1y |
| Decisions | 30d (DDB) | 1y (S3) | 2y |
| Audit logs | 90d (S3) | 2y (Glacier) | 5y |

## Cost estimate (1,000 users)

| Service | Monthly |
|---------|---------|
| Lambda | ₹1,500 |
| DynamoDB | ₹3,000 |
| EventBridge | ₹500 |
| S3 | ₹600 |
| Amazon Connect/SNS | ₹2,000 |
| CloudWatch | ₹800 |
| **Total** | **₹8,400** |
| **Per user** | **₹8.40** |

## Security

- TLS 1.2+ in transit
- KMS encryption at rest
- IAM least privilege roles
- API Gateway rate limiting (100 req/min)
- Synthetic data only (no real PII)

## Monitoring

### CloudWatch metrics
- events/sec
- governor_decisions/sec
- interventions/sec
- circuit_breaker_activations
- fairness_index

### Alarms
- Pipeline lag >5 min
- Error rate >5%
- Governor rejection >30%
- Circuit breaker active

## Deployment

### SAM template (minimal)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  EventBus:
    Type: AWS::Events::EventBus
    Properties:
      Name: EACOEvents

  CredibilityFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/credibility/
      Handler: app.handler
      Runtime: python3.11
      Events:
        EventRule:
          Type: EventBridgeRule
          Properties:
            EventBusName: !Ref EventBus
            Pattern:
              source: [imd, mandi, transport]

  GovernorFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/governor/
      Handler: app.handler
      Runtime: python3.11
      Timeout: 60
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref UsersTable

  UsersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: PK
          AttributeType: S
        - AttributeName: SK
          AttributeType: S
      KeySchema:
        - AttributeName: PK
          KeyType: HASH
        - AttributeName: SK
          KeyType: RANGE
```

## What We Will Actually Demo

- Inject synthetic IMD flood alert 
- Credibility Engine assigns 0.95
- Insight computes NecessityScore=0.82
- Governor checks fairness 
- Human approval (simulated)
- SMS sent to farmer
- Decision logged to S3
- Dashboard shows fairness metrics

## Synthetic data generation

```python
import random
from datetime import datetime, timedelta

def generate_farmers(n=100):
    regions = ["Punjab-Ludhiana", "Maharashtra-Pune", "Karnataka-Mysore"]
    farmers = []
    for i in range(n):
        farmers.append({
            "user_id": f"F-{random.choice(regions).split('-')[0]}-{i:04d}",
            "region": random.choice(regions),
            "phone": f"+91-{random.randint(7000000000, 9999999999)}",
            "crop": random.choice(["wheat", "rice", "cotton"]),
            "opted_in": True
        })
    return farmers

def generate_weather_alert():
    return {
        "type": "weather_alert",
        "source": "IMD",
        "severity": "high",
        "region": "Punjab-Ludhiana",
        "coordinates": [30.9, 75.8],
        "timestamp": datetime.utcnow().isoformat() + "Z"
    }

def generate_mandi_prices(days=30):
    prices = []
    base = 2100
    for d in range(days):
        prices.append({
            "commodity": "wheat",
            "market": "Ludhiana",
            "price": base + random.randint(-100, 100),
            "unit": "INR/quintal",
            "timestamp": (datetime.utcnow() - timedelta(days=d)).isoformat() + "Z"
        })
    return prices
```

## Operational runbook

### Failure: Pipeline lag >5 min
1. Check EventBridge metrics
2. Scale Lambda concurrency
3. Review DynamoDB throttling
4. Verify no AWS outages

### Failure: Governor not deciding
1. Check Lambda logs
2. Verify DynamoDB connectivity
3. Review recent deployments
4. Rollback if needed

### Failure: High SMS costs
1. Check rate limiting (10/user/day)
2. Review necessity thresholds
3. Adjust fairness penalties
4. Enable cost alarms

## Limitations

- Single-region (pilot-scale)
- Eventual consistency in fairness calculations
- SMS delivery depends on GSM
- Supports ~5,000 users before optimization needed
- Synthetic data only (MVP)

## Ethical considerations

**Autonomy**: System advises, humans decide. No autonomous execution.

**Fairness**: Seller exposure <20%, diversity >0.6, price deviation <15%.

**Transparency**: All decisions logged. Audit API for regulators.

**Privacy**: Synthetic data only. No real PII in MVP.

**Accountability**: Clear chain: user → operator → vendor. No autonomous commitments.
