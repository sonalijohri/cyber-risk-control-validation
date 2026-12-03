# 2nd-Line Cyber Risk Control Validation & Exception Workflow

A structured governance workflow for validating technical controls against live operating evidence, managing time-bound risk exceptions, and rolling up owner-level exposure for Risk, Audit, and Technology leadership.

## Control Validation Flow

```mermaid
flowchart TD
    A["1. Scope & Inherent Risk<br/>CRI Profile v2.2 + Business Impact"] --> B["2. Request Live Operating Proof<br/>Entra ID RBAC • Sentinel KQL • Cortex XQL • Rapid7 • Intune/GPOs"]
    B --> C{"3. Evidence Quality Gate<br/>Policy PDF or undated screenshot?"}
    C -->|"Yes (Design Only)"| D["Push Back Collaboratively<br/>Request 1 timestamped live tool export"]
    D --> B
    C -->|"No (Live Proof)"| E{"4. Operating Effectively?"}
    E -->|"Yes"| F["Log Validated Control<br/>Close in ServiceNow"]
    E -->|"No (Gap Found)"| G{"5. Remediate Within SLA?"}
    G -->|"Yes"| H["Track Remediation to Closure<br/>ServiceNow Workflow + Re-verify in Tool"]
    G -->|"No (Blocked)"| I["Formal Risk Exception Path<br/>Verify Compensating Control + Named Owner + Hard Expiry"]
    H --> J["6. Executive Risk Roll-Up<br/>Rapid7 → Power Automate → Power BI by Owner"]
    I --> J
```

## Evidence Validation Standard

| Control Check | Design Proof (Insufficient Alone) | Operating Proof (Required for Sign-Off) |
| :--- | :--- | :--- |
| **Privileged Access / IAM** | Written IAM policy or verbal attestation | Timestamped Entra ID RBAC role assignment export & review log |
| **Endpoint & Vulnerability Coverage** | Standard patching procedure PDF | Reconciled Rapid7 & Cortex XDR asset inventory + SLA aging export |
| **Logging & Monitoring** | Architecture diagram showing SIEM | Live Microsoft Sentinel KQL query output confirming active telemetry |
| **Risk Exceptions** | Informal email approval | ServiceNow exception ticket with compensating control, named owner, and expiry date |
