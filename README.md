# Meeting Minutes Skill Suite

**Four specialized, evidence-based meeting skills for operational follow-up.**  
[简体中文](README.zh-CN.md) · Version 1.0.0

## Download v1.0.0

Download the complete source bundle (including all directories, schemas, templates, tests, and automation) or a standalone Skill ZIP. Extract the complete source bundle before using the directory-based commands below.

- [Complete source bundle / 完整源码包](meeting-minutes-skill-suite-v1.0.0.zip)
- [Training Meeting](training-meeting-v1.0.0.zip)
- [AR Follow-up Meeting](ar-follow-up-meeting-v1.0.0.zip)
- [Delivery Meeting](delivery-meeting-v1.0.0.zip)
- [RMA Meeting](rma-meeting-v1.0.0.zip)

Transform authorized transcripts, recorded meetings and prior minutes into trustworthy meeting records, linked action items, history comparisons and reusable knowledge. Designed for business teams that need closure and traceability, not merely a meeting summary.

## Choose a skill

| Skill | Scope | Distinctive outputs |
|---|---|---|
| [Training Meeting](training-meeting-v1.0.0.zip) | SOP/WI, systems, onboarding, policies, products, skills | Full Level 3 knowledge base, procedures, FAQ, rule changes |
| [AR Follow-up Meeting](ar-follow-up-meeting-v1.0.0.zip) | Receivables, invoices, commitments, disputes, credit risk | Payment tracking, aging, commitment vs actual, risk |
| [Delivery Meeting](delivery-meeting-v1.0.0.zip) | Customer delivery, production, backlog, pull-in/push-out | CRD/CDD gap, changes, recovery plans, quantity tracking |
| [RMA Meeting](rma-meeting-v1.0.0.zip) | Complaints, returns, quality investigations, 8D/CAPA | Lifecycle tracking, root cause status, corrective/preventive actions, closure evidence |

Each folder is self-contained. Mixed meetings may combine multiple modules. There is no mandatory company-specific system, account, or AI provider.

## Workflow

```mermaid
flowchart LR
  I[Authorized transcripts or media] --> E[Host AI extracts evidence]
  H[Previous snapshot] --> M[Reconcile history]
  E --> V[JSON schema and semantic checks]
  V --> M
  M --> Q[Review conflicts and evidence]
  Q --> O[Markdown, Word, Excel, email draft, JSON]
  O --> H
```

**Inputs:** Teams transcript, previous minutes and action tracker, meeting audio or video if the host supports authorized transcription.  
**Outputs:** Meeting Minutes, Action Tracker, Email-ready draft, Progress Tracking, Executive Summary, Training Knowledge Base. Supports Markdown, DOCX, XLSX, Outlook-ready plain text, and JSON.

Excel tracker: Overview with formulas and chart, 21 core action columns plus lifecycle flags, status dropdown, overdue formatting, filters and freeze panes, Business Tracker, Progress Comparison, Change Log, Open Issues, Data Dictionary. JSON is the portable structured snapshot, Excel is a review surface, Markdown is the archive.

## Install a single skill

1. Download or clone this repository.
2. Copy the complete selected folder (e.g. `delivery-meeting/`) into the skill directory of your host; do not copy only SKILL.md.
3. Ask the AI to use the skill with authorized inputs. For hosts without a skill directory, provide the SKILL.md and referenced assets as permitted instructions/knowledge.
4. For optional local exports, install dependencies in an approved Python environment:
   ```sh
   cd delivery-meeting
   python -m pip install -r scripts/requirements.txt
   ```
   No network is used by the runtime scripts; dependency installation is a separate, user-authorized action.

Example prompts:
- “Use the training-meeting skill to convert this Teams transcript into Level 3 knowledge documentation and an FAQ. Output Chinese.”
- “Use ar-follow-up-meeting with today's transcript and last meeting's snapshot. Compare actual payments with confirmed commitments, retain open disputes, prepare an English Outlook draft.”
- “Use delivery-meeting to compare CRD, prior confirmed date and latest confirmed date. Keep tentative dates separate and create an internal tracker.”
- “Use rma-meeting to track 8D/CAPA progress, distinguish hypotheses from verified root causes and draft a reviewed customer version.”

## Use the deterministic tools

The AI host extracts an evidence-linked JSON draft using the supplied schema/blank example. The CLI **does not transcribe media or call an AI model**. Validate content against the original source, then run:
```sh
python scripts/meeting_cli.py validate draft.json
python scripts/meeting_cli.py merge draft.json --previous last_snapshot.json --out snapshot.json
python scripts/meeting_cli.py export snapshot.json --out-dir exports/version-2
```
Omit `--previous` for the first meeting. Add `--config /authorized/config.yaml` when needed. To select formats/outputs, use `--formats markdown docx xlsx email json` and `--outputs minutes summary tracker progress knowledge email`. The CLI never overwrites an existing output directory. See [data contract](shared-rules/data-contract.md).

## Rules and safety

- Facts, decisions, commitments, proposals, unknowns and AI suggestions stay separate. Every critical statement is evidence-linked; missing information is TBC.
- Action IDs remain stable; due-date and owner changes are logged. Task completion and business closure are distinct; Overdue is an independent attribute. Unmentioned history remains; ambiguous matches require review.
- User-defined business rules, vocabulary, risk thresholds, calendar/holidays, format, audience, templates and branding via [configuration](config.example.yaml). No threshold means no arbitrary rating. User templates take priority; only explicitly supported slots/tabs are filled automatically; arbitrary templates require host tools.
- Internal and customer projections are separate. External wording requires explicit authorization. No automatic email, production system edits, financial approvals, customer commitments, third-party transfers, or public release of business data.
- Do not place real transcripts, customer information, workspaces, history, outputs, tokens or redaction maps in this repository. Examples are fictional.

## Portability and limitations

Designed around the Agent Skills folder convention for compatible hosts (Codex, Claude Code, WorkBuddy and other agents); see [adapters](adapters/adapters.md). Host capabilities and versions vary and are not certified. Local CLI validation and exports were tested with fictional inputs; source verification, text translation, arbitrary native template adaptation, risk meaning, and approved external wording remain a host/combined human review responsibility. Audio/video transcription depends on authorized platform tools; if unavailable, supply a transcript. XLSX formula recalculation occurs in a spreadsheet engine; the tests check formula structure and file opening, not every Excel/LibreOffice version. No automatic knowledge-base or ERP integration is installed.

## Repository layout

```
training-meeting/         standalone skill
ar-follow-up-meeting/     standalone skill
delivery-meeting/         standalone skill
rma-meeting/              standalone skill
shared-rules/             canonical shared reference
templates/                default text templates
schemas/                  canonical JSON schema and blank draft
adapters/                 platform integration notes
scripts/                  public package checks
tests/                    regression runner
examples/                 synthetic transcript and draft
config.example.yaml       optional configuration
```

Shared references and scripts are bundled in each standalone skill to allow independent installation. Run the consistency check after edits:
```sh
python scripts/check_suite.py
python -m unittest discover -s training-meeting/scripts -p 'test_*.py' -v
```

See [CHANGELOG](CHANGELOG.md). 
