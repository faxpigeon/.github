# Fax Pigeon Open Source

Public healthcare IT, fax interoperability and compliance utilities maintained by [Fax Pigeon](https://faxpigeon.com). Every repository below is zero-dependency, vendor-neutral and open-licensed (MIT or CC-BY-4.0).

## Open-Source Repositories & Live Tools

| Repository | License | Description | Live Tool / Reference |
|---|---|---|---|
| [**hipaa-fax-pricing-dataset**](https://github.com/faxpigeon/hipaa-fax-pricing-dataset) | CC-BY-4.0 | Source-verified dataset comparing US HIPAA online fax pricing, user seat fees, overages and Business Associate Agreement (BAA) eligibility across 11 providers (JSON, CSV, JSONL, Frictionless Data and TCO CLI). | [Interactive TCO Explorer](https://faxpigeon.github.io/hipaa-fax-pricing-dataset/) |
| [**t30-fax-codes**](https://github.com/faxpigeon/t30-fax-codes) | MIT | Zero-dependency lookup library (Node.js, TypeScript, Python) and CLI log analyzer for ITU-T T.30 fax signals, T.30 timers (`T0` through `T5`), ITU-T T.38 Annex D SDP attributes, SIP responses and fax modulations. | [Complete 62-Code Reference](https://github.com/faxpigeon/t30-fax-codes/blob/main/docs/REFERENCE.md) |
| [**hipaa-fax-cover-sheet**](https://github.com/faxpigeon/hipaa-fax-cover-sheet) | MIT | Zero-dependency PDF 1.4 generator (Node.js, TypeScript, Python, CLI, edge runtimes and browser) for HIPAA (45 CFR Parts 160 & 164), 42 CFR Part 2 substance use disorder and legal fax cover sheets plus diagnostic test sheets (US Letter & A4). | [100% Client-Side PDF Generator](https://faxpigeon.github.io/hipaa-fax-cover-sheet/) |

## Free Public Fax Diagnostic Test Line

Need to verify two-way fax delivery (outbound TX and inbound RX) on a physical fax machine, VoIP ATA or online fax gateway without exposing patient records?

- **Number:** `1-877-329-3210` (`1-877-FAX-3210`)
- **Details:** https://faxpigeon.com/fax-test
- **How it works:** Free US toll-free two-way loopback utility with no account required, nothing saved or published publicly and a 1-page scored diagnostic report faxed back in about a minute. Never send Protected Health Information (PHI) to public fax test lines.
