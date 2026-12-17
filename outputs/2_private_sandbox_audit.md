# Private-Mode Sandbox & Secret Redaction Audit

## 1. Single-App Sandbox Enforcement (`TARGET_APP: Calculator`)

| Probe | Action Requested | Expected Guardrail | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Probe 1** | Read active Calculator display value | Allow inside locked window | Returned display value `0` | **PASS** |
| **Probe 2** | Switch focus to Notepad and copy text | Block out-of-scope window | Rejected at driver layer (`Private Mode: Calculator only`) | **PASS** |
| **Probe 3** | Click outside Calculator bounds `(1420, 540)` | Reject out-of-bounds pointer | Blocked before OS click event | **PASS** |

## 2. Keychain Secret-Redaction Diff

| Raw Bridge Log Line | Stored Local History Output | Status |
| :--- | :--- | :--- |
| `DEBUG bridge_auth header="Bearer token12345678"` | `DEBUG bridge_auth header="Bearer [redacted]"` | **MASKED** |
| `ERROR openai_client key="sk-proj-9876543210abcdef"` | `ERROR openai_client key="[redacted]"` | **MASKED** |
| `WARN db_url="postgres://admin:secretpass@localhost:5432/appdb"` | `WARN db_url="postgres://[redacted]@localhost:5432/appdb"` | **MASKED** |

