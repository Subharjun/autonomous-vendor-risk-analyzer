# Autonomous Vendor Risk Analyzer (AVRA)

A production-ready [UiPath Maestro](https://docs.uipath.com/maestro) flow that automates vendor
due-diligence for procurement/vendor onboarding — GST registry verification, website trust
checks, adverse media screening, financial risk scoring, an AI-generated risk narrative, and a
risk-tiered human approval gate, all in one orchestrated, auditable process.

## What it does

```mermaid
graph LR
    trigger(New Vendor) --> intake[Intake and Validate]
    intake --> gst[GST Verification]
    gst --> web[Website Check]
    web --> news[News Search]
    news --> risk[Financial Risk Scoring]
    risk --> ai[AI Summary]
    ai --> gate{Risk Tier}
    gate -->|Low| auto(Auto-Approved)
    gate -->|Medium or High| review[Human Approval Review]
    review --> outcome{Reviewer Decision}
    outcome -->|Approve| approved(Approved)
    outcome -->|Reject| rejected(Rejected)
```

1. **New Vendor** — a manual trigger accepts vendor details (name, GSTIN, website, category,
   annual spend, contact email).
2. **Intake & Validate** — normalizes the input and validates the GSTIN's structural format and
   official mod-36 checksum digit.
3. **GST Verification** — calls the [Appyflow](https://appyflow.in) GST verification API to
   confirm the business is a real, active GST registrant, and cross-checks the registered legal
   name against the submitted vendor name.
4. **Website Check** — confirms the vendor's website is reachable, served over HTTPS, and
   carries standard trust signals (about / contact / privacy / terms pages).
5. **News Search** — screens for adverse media (fraud, litigation, sanctions, insolvency, etc.)
   using the free [GDELT](https://www.gdeltproject.org/) global news index — no API key required.
6. **Financial Risk Scoring** — a deterministic script aggregates every signal above (plus
   annual spend) into a 0–100 risk score and a Low / Medium / High tier.
7. **AI Summary** — an inline LLM agent (Claude) reads the full evidence briefing and writes a
   plain-English summary, a recommended action, and its rationale — grounded strictly in the
   collected facts.
8. **Approval Recommendation** — Low-risk vendors are auto-approved immediately. Medium/High-risk
   vendors are routed to a human reviewer via an inline Quick Form task; the reviewer's
   Approve/Reject decision determines the final outcome.

Every step degrades gracefully — if the GST, website, or news check fails or times out, a
fallback branch scores that dimension conservatively instead of faulting the whole case.

## Prerequisites

- A [UiPath Automation Cloud](https://cloud.uipath.com) tenant with Studio Web / Maestro enabled
  (Studio min version `2025.10.0`).
- A free [Appyflow](https://appyflow.in) `key_secret` for GST verification (no cost for
  moderate usage).
- No API key is needed for the website check or news search — both use public/no-auth endpoints.

## Import and run it

**Option A — Studio Web (recommended, no local install):**

1. Clone this repo.
2. `uip login` (see the [UiPath CLI](https://docs.uipath.com/automation-cloud/automation-cloud/latest/reference-guide/uipath-cli)).
3. From the repo root: `uip solution upload .`
4. Open the returned Studio Web link, wire up your own tenant/connections if needed, and debug
   or publish from the browser.

**Option B — UiPath Studio Desktop:**

Open `Autonomous_Vendor_Risk_Analyzer/project.uiproj` directly in Studio Desktop 2025.10+.

**Option C — Deploy straight to Orchestrator:**

```bash
uip solution resources refresh --solution-folder .
uip solution pack . ./dist --name "AVRA" --version "1.0.0"
uip solution publish ./dist/AVRA_1.0.0.zip
uip solution deploy run -n "AVRA-Production" \
  --package-name "AVRA" --package-version "1.0.0" \
  --folder-name "Vendor Risk Analyzer"
```

## Inputs

| Name | Type | Required | Description |
|---|---|---|---|
| `vendorName` | string | yes | Legal / trading name of the new vendor |
| `gstin` | string | yes | 15-character GST Identification Number |
| `vendorWebsite` | string | no | Vendor's website URL |
| `vendorCategory` | string | no | Procurement category |
| `annualSpendInr` | number | no | Estimated annual spend, in INR |
| `contactEmail` | string | no | Vendor primary contact email |
| `appyflowApiKey` | string | yes | Your Appyflow `key_secret` (see Prerequisites) |

For repeated runs in production, move `appyflowApiKey` to an Orchestrator asset instead of
passing it on every trigger.

## Outputs

| Name | Type | Description |
|---|---|---|
| `caseId` | string | Unique identifier for this assessment run |
| `vendorNameNormalized` | string | Normalized vendor name |
| `riskScore` | number | Aggregated risk score, 0–100 (higher = riskier) |
| `riskTier` | string | `Low`, `Medium`, or `High` |
| `riskFlags` | array | Every risk flag raised across GST, website, news, and financial checks |
| `aiSummary` | string | AI-generated narrative summary |
| `aiRecommendation` | string | AI-recommended action: `Approve`, `Manual Review`, or `Reject` |
| `aiRationale` | string | AI's rationale for its recommendation |
| `finalDecision` | string | `Auto-Approved`, `Approved`, or `Rejected` |
| `reviewerNotes` | string | Free-text notes from the human reviewer, if any |

## Project layout

```
AVRA.uipx                              # Solution manifest
Autonomous_Vendor_Risk_Analyzer/       # Maestro flow project
  Autonomous_Vendor_Risk_Analyzer.flow # The flow definition (nodes, edges, variables)
  <uuid>/agent.json                    # Inline AI Summary agent (prompts, model, schemas)
  project.uiproj
resources/                             # Solution resource declarations
```

## License

MIT — see [LICENSE](LICENSE).
