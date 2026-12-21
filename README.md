![Al Tikhonou — Hands-on CTO, Principal Engineer, Software Architect](assets/banner.png)

# Hands-on CTO | Principal Engineer | Software Architect

**Distributed Systems · High-Load Architecture · Performance Engineering**

📍 Montevideo, Uruguay · Remote worldwide · Available for international contracts

## Professional Introduction

I’ve spent 17 years building software where performance, correctness and reliability have direct business consequences.

From telecom billing and financial transaction processing to blockchain infrastructure and multibeam hydrographic surveys, my work has consistently involved complex systems operating under demanding conditions.

I’ve scaled an engineering organization from 6 to 60 people, and I still write code, investigate performance bottlenecks and build engineering tools.

[![Portfolio](https://img.shields.io/badge/Portfolio-0b1b2b?style=for-the-badge&logo=googlechrome&logoColor=38bdf8)](https://alxtikhonov.github.io/portfolio.html)
[![Download CV](https://img.shields.io/badge/Download_CV-PDF-0b1b2b?style=for-the-badge&logo=adobeacrobatreader&logoColor=38bdf8)](https://alxtikhonov.github.io/assets/Al-Tikhonou-Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Al_Tikhonou-0b1b2b?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/alasdair-thichonov/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-River_Survey_Replay-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=07111c&labelColor=0b1b2b)](https://alxtikhonov.github.io/river-survey-replay/)

Writing on [Medium](https://medium.com/@alasdair.thichonov).

## Engineering by Numbers

| Result | Measurement conditions | Source |
|---|---|---|
| **101,000 measurements** in the River Survey Replay demo dataset | Clean synthetic demo: 1,000 pings × 101 beams | [benchmark](https://github.com/alxtikhonov/river-survey-replay/blob/main/docs/benchmark.json) |
| **20.5 ms** worst single rewind across five runs | River Survey Replay 2D playback, recorded test machine; budget 250 ms | [benchmark](https://github.com/alxtikhonov/river-survey-replay/blob/main/docs/benchmark.json) |
| **500,000 synthetic CDRs** | CDR Billing benchmark dataset: 250k Medio + 250k Sonus records, ~0.1% malformed, ~0.05% duplicate | [benchmark](https://github.com/alxtikhonov/cdr_billing/blob/main/benchmarks/RESULTS.md) |
| **19,142 records/sec** | CDR Billing, 1 worker on 1 CPU, 500,000 synthetic records; environment-specific, not a production throughput claim | [benchmark](https://github.com/alxtikhonov/cdr_billing/blob/main/benchmarks/RESULTS.md) |
| **6 → 60 people** scaled | Engineering organization growth | Self-reported leadership experience |

All performance figures are published with their hardware and workload conditions in the linked benchmark files.

## Professional Highlights

| Area | Evidence |
|---|---|
| Experience | 17 years in software engineering |
| Leadership | Scaled an engineering group from 6 to 60 |
| Architecture | Distributed and high-throughput systems |
| Industries | Fintech, Telecom, Web3, Geospatial |
| Languages | Go, Python, C++ |
| International | Remote engineering and consulting |

## Selected Engineering Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/alxtikhonov/perf_doctor"><img src="assets/projects/perf_doctor.png" alt="perf_doctor" width="100%"></a>

### [perf_doctor](https://github.com/alxtikhonov/perf_doctor)
**Performance Engineering**  
Diagnoses scalability bottlenecks by correlating load-test results, infrastructure metrics and application behaviour, separating measured evidence from hypotheses and recommending targeted experiments.  
**Stack:** Python, statistics, evidence model, CLI  
[Source](https://github.com/alxtikhonov/perf_doctor) · [Documentation](https://github.com/alxtikhonov/perf_doctor#documentation) · [Sample output](https://github.com/alxtikhonov/perf_doctor/tree/main/examples)
</td>
<td width="50%" valign="top">
<a href="https://github.com/alxtikhonov/cdr_billing"><img src="assets/projects/cdr_billing.png" alt="cdr_billing" width="100%"></a>

### [cdr_billing](https://github.com/alxtikhonov/cdr_billing)
**Enterprise Architecture**  
Wholesale VoIP billing pipeline: CDR processing, deduplication, rate matching, routing, reconciliation and margin analysis, with multiprocessing and DuckDB engines.  
**Stack:** Python, DuckDB, Parquet/CSV, multiprocessing  
[Source](https://github.com/alxtikhonov/cdr_billing) · [Architecture](https://github.com/alxtikhonov/cdr_billing/blob/main/docs/architecture.md) · [Benchmarks](https://github.com/alxtikhonov/cdr_billing/blob/main/benchmarks/RESULTS.md)
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/alxtikhonov/web3load"><img src="assets/projects/web3load.png" alt="web3load" width="100%"></a>

### [web3load](https://github.com/alxtikhonov/web3load)
**Distributed Systems**  
Open-source Go framework for evaluating blockchain RPC infrastructure, transaction processing and smart-contract performance.  
**Stack:** Go, RPC, EVM, load generation, reporting  
[Source](https://github.com/alxtikhonov/web3load) · [Docs](https://github.com/alxtikhonov/web3load/tree/main/docs)
</td>
<td valign="top">
<a href="https://github.com/alxtikhonov/river-survey-replay"><img src="assets/projects/river-survey-replay.png" alt="River Survey Replay" width="100%"></a>

### [River Survey Replay](https://github.com/alxtikhonov/river-survey-replay)
**Geospatial Engineering**  
Turns recorded multibeam runs into an auditable QA replay: real NOAA NCEI fragments, 3D bathymetry, slope-aware outlier detection, overlap comparison, GeoTIFF and survey QA reports.  
**Stack:** JavaScript, Canvas, Web Worker, Python, Go  
[**Live Demo**](https://alxtikhonov.github.io/river-survey-replay/) · [Source](https://github.com/alxtikhonov/river-survey-replay) · [Sample QA Report](https://github.com/alxtikhonov/river-survey-replay/blob/main/examples/faulty/survey-qa-report.md)
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/alxtikhonov/deployment-risk-analyzer"><img src="assets/projects/deployment-risk-analyzer.png" alt="deployment-risk-analyzer" width="100%"></a>

### [deployment-risk-analyzer](https://github.com/alxtikhonov/deployment-risk-analyzer)
**Infrastructure**  
Validates Terraform, Helm charts and Kubernetes manifests, applies policy checks, scores deployment risk and produces PR-ready security and reliability reports.  
**Stack:** Python, policy engine, Terraform/Helm/Kubernetes  
[Source](https://github.com/alxtikhonov/deployment-risk-analyzer) · [Docs](https://github.com/alxtikhonov/deployment-risk-analyzer/tree/main/docs)
</td>
<td valign="top">
<a href="https://github.com/alxtikhonov/high-volume-billing-example"><img src="assets/projects/high-volume-billing-example.png" alt="high-volume-billing-example" width="100%"></a>

### [high-volume-billing-example](https://github.com/alxtikhonov/high-volume-billing-example)
**Backend Architecture**  
Go example of a billing transaction path with API, workers, Redis and PostgreSQL under load. Complements cdr_billing: this project demonstrates the online high-volume architecture, while cdr_billing focuses on batch CDR rating, reconciliation and margin analysis.  
**Stack:** Go, Redis, PostgreSQL, Docker  
[Source](https://github.com/alxtikhonov/high-volume-billing-example)
</td>
</tr>
</table>

## Interactive Demos

[![Open the River Survey Replay live demo](https://img.shields.io/badge/OPEN_LIVE_DEMO-River_Survey_Replay-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=07111c)](https://alxtikhonov.github.io/river-survey-replay/)

- **River Survey Replay:** [launch the interactive replay](https://alxtikhonov.github.io/river-survey-replay/) — synthetic and real cruise data, 3D bathymetry, overlap QA, GeoTIFF and survey reports.
- **Engineering portfolio site:** [alxtikhonov.github.io](https://alxtikhonov.github.io/) — case studies, architecture diagrams, benchmarks, articles and downloadable résumé.

## QA automation for n8n

I published three open-source packages on npm under [Oskerine](https://github.com/oskerine). Each works independently in an n8n workflow.

| Package | What you can test or automate | Release |
| --- | --- | --- |
| [QA Toolkit](https://github.com/oskerine/n8n-nodes-qa-toolkit) | Assert status, latency, JSON paths, JSON Schema and text with regex; compare responses, check SLA and generate seeded test data. | [![npm version](https://img.shields.io/npm/v/n8n-nodes-qa-toolkit.svg)](https://www.npmjs.com/package/n8n-nodes-qa-toolkit) |
| [Mailosaur](https://github.com/oskerine/n8n-nodes-mailosaur) | Test sign-up links, password resets and SMS codes in a test inbox. | [![npm version](https://img.shields.io/npm/v/n8n-nodes-mailosaur.svg)](https://www.npmjs.com/package/n8n-nodes-mailosaur) |
| [TestRail](https://github.com/oskerine/n8n-nodes-testrail) | Create runs from CI and submit test results in bulk. | [![npm version](https://img.shields.io/npm/v/n8n-nodes-testrail.svg)](https://www.npmjs.com/package/n8n-nodes-testrail) |

## SLA and API test gates for Python

Under the same Oskerine organization I publish Python packages that bring SLA checks into CI and pytest:

| Package | What it does | Release |
| --- | --- | --- |
| [api-sla-gate](https://github.com/oskerine/api-sla-gate) | Declare HTTP probes and SLA budgets in YAML; run them as a CLI or GitHub Action with assertions, warm-up probes and JSON/Markdown reports. | [![PyPI version](https://img.shields.io/pypi/v/api-sla-gate.svg)](https://pypi.org/project/api-sla-gate/) |
| [pytest-sla](https://github.com/oskerine/pytest-sla) | `@pytest.mark.sla` latency, availability and error-rate budgets for pytest, with nearest-rank percentiles, reports and warm-up samples excluded from statistics. | [![PyPI version](https://img.shields.io/pypi/v/pytest-sla.svg)](https://pypi.org/project/pytest-sla/) |
| [pytest-mailosaur](https://github.com/oskerine/pytest-mailosaur) | pytest fixtures for Mailosaur email and SMS tests: unique addresses, waiting, code and link extraction, TOTP, attachment downloads and cleanup. | [![PyPI version](https://img.shields.io/pypi/v/pytest-mailosaur.svg)](https://pypi.org/project/pytest-mailosaur/) |

## Open Source Contributions

Selected contributions to external open-source projects. I work on code I use in production and through independent review.

Recent public activity (December 2026): **126 commits across 20 repositories** and **29 pull requests across 10 repositories**.

Auto-updated contribution chain (external repos with accepted PRs): [alxtikhonov.github.io/open-source.html](https://alxtikhonov.github.io/open-source.html).

| Project | Contribution | Status |
|---|---|---|
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [feat(JWT001): port to Ruby — JWT.decode with a nil key or verify=false](https://github.com/loophalt/loophalt/pull/1122) | Merged |
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [feat(CORS001): port to Ruby — wildcard Access-Control-Allow-Origin](https://github.com/loophalt/loophalt/pull/1113) | Merged |
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [fix(CMD002): honor Python allowlist guards](https://github.com/loophalt/loophalt/pull/1047) | Merged |
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [fix(cache): treat replayed cache entries as untrusted input](https://github.com/loophalt/loophalt/pull/742) | Merged |
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [feat(PLG001): flag Go plugins loaded from a user-controlled path](https://github.com/loophalt/loophalt/pull/761) | Merged |
| [loophalt/loophalt](https://github.com/loophalt/loophalt) | [feat(LIB001): flag native libraries loaded from a user-controlled path](https://github.com/loophalt/loophalt/pull/760) | Merged |
| [chandraphp/bedrock-core](https://github.com/chandraphp/bedrock-core) | [test: cover RetryPolicy edge cases](https://github.com/chandraphp/bedrock-core/pull/30) | Merged |
| [CedricBonjour/nanocell-csv](https://github.com/CedricBonjour/nanocell-csv) | [fix(export): keep JSON keys unique when a suffixed header collides](https://github.com/CedricBonjour/nanocell-csv/pull/86) | Merged |
| [n-IA-hane/esphome-intercom](https://github.com/n-IA-hane/esphome-intercom) | [fix: keep browser preferences changed before the account endpoint resolves](https://github.com/n-IA-hane/esphome-intercom/pull/180) | Merged |
| [OfinTech/ofinTech-Desk](https://github.com/OfinTech/ofinTech-Desk) | [docs: the statement corpus holds six shapes, not four](https://github.com/OfinTech/ofinTech-Desk/pull/116) | Merged |
| [OfinTech/ofinTech-Desk](https://github.com/OfinTech/ofinTech-Desk) | [test(fixtures): read a statement from a workbook's second tab](https://github.com/OfinTech/ofinTech-Desk/pull/113) | Merged |
| [bloomberg/causal-ts](https://github.com/bloomberg/causal-ts) | [fix(regime): do not assign a regime to a row with a missing indicator](https://github.com/bloomberg/causal-ts/pull/266) | Merged |
| [CyCoreSystems/ari](https://github.com/CyCoreSystems/ari) | [fix(native): add a FailFast option to Connect](https://github.com/CyCoreSystems/ari/pull/196) | Open |
| [emiago/sipgo](https://github.com/emiago/sipgo) | [feat(transport): send the RFC 5626 CRLF keep-alive on idle TCP/TLS](https://github.com/emiago/sipgo/pull/417) | Open |
| [emiago/sipgo](https://github.com/emiago/sipgo) | [fix(server): register the UDP listener before signalling readiness](https://github.com/emiago/sipgo/pull/418) | Open |

### Upstream projects & forks

Selected upstream projects and libraries I use and contribute to:

- [NanoCell CSV](https://github.com/alxtikhonov/nanocell-csv) — CSV viewer and editor; [upstream](https://github.com/CedricBonjour/nanocell-csv) · [live app](https://www.nanocell-csv.com/app/?sample=base-sample.csv)
- [Loophalt](https://github.com/alxtikhonov/loophalt) — static security scanner; [upstream](https://github.com/loophalt/loophalt) · [website](https://frinjo.me/loophole)
- [DeepGym](https://github.com/alxtikhonov/deepgym) — verifiable evaluation environments; [upstream](https://github.com/DeepGym/deepgym) · [website](https://deepgym.io)
- [OfinTech Desk](https://github.com/alxtikhonov/ofinTech-Desk) — finance workflow desk; [upstream](https://github.com/OfinTech/ofinTech-Desk) · [website](https://ofintech.ai/)
- [esphome-intercom](https://github.com/alxtikhonov/esphome-intercom) — VoIP stack for Home Assistant and ESPHome; [upstream](https://github.com/n-IA-hane/esphome-intercom)
- [causal-ts](https://github.com/alxtikhonov/causal-ts) — causal discovery for multivariate time series; [upstream](https://github.com/bloomberg/causal-ts)
- [python-nameparser](https://github.com/alxtikhonov/python-nameparser) — human-name parser for Python; [upstream](https://github.com/derek73/python-nameparser)
- [ari](https://github.com/alxtikhonov/ari) — Go library for the Asterisk REST Interface; [upstream](https://github.com/CyCoreSystems/ari)
- [sipgo](https://github.com/alxtikhonov/sipgo) — Go SIP stack; [upstream](https://github.com/emiago/sipgo)
- [bedrock-core](https://github.com/alxtikhonov/bedrock-core) — upstream: [chandraphp/bedrock-core](https://github.com/chandraphp/bedrock-core)

## Technical Expertise

| Domain | Technologies & Expertise |
|---|---|
| Languages | Go, Python, C++, SQL |
| Architecture | Distributed Systems, Microservices, Event-Driven Architecture |
| Performance | Load Testing, Profiling, Capacity Planning, Bottleneck Analysis |
| Databases | PostgreSQL, MongoDB, DuckDB |
| Infrastructure | AWS, Kubernetes, Docker, Terraform |
| Data Engineering | Apache Kafka, Stream Processing, ETL |
| Telecommunications | SIP, VoIP, CDR, Rating, Billing, Reconciliation |
| Blockchain | Web3, RPC, Smart Contracts, Performance Testing |
| Geospatial | GIS, GNSS, GPS, GLONASS, Raster & Vector Processing |
| Hydrography | Multibeam Sonar, Bathymetry, Survey QA/QC |
| GIS Software | ArcGIS, QGIS, MapInfo |
| Leadership | Engineering Management, Technical Strategy, Team Scaling |

## Engineering Leadership

My experience extends from hands-on software development to leading multidisciplinary engineering organizations.

- Engineering team development and scaling
- Software architecture and technical strategy
- Performance engineering and quality assurance
- Infrastructure and operational efficiency
- Technical mentoring and engineering processes
- Translating business requirements into engineering decisions

**Verified example:** scaled an engineering group from 6 to 60 people, combining team growth with hands-on architecture and delivery.

## Industry Experience

Fintech · Telecommunications · Web3 / blockchain infrastructure · Geospatial and hydrographic data processing · High-volume billing and rating · Real-time SIP/VoIP platforms · Performance engineering and developer tooling.

## Contact & Availability

📍 **Montevideo, Uruguay · Remote worldwide · Available for international contracts**

- GitHub: [alxtikhonov](https://github.com/alxtikhonov)
- LinkedIn: [Al Tikhonou](https://www.linkedin.com/in/alasdair-thichonov/)
- Email: [alasdair.thichonov@outlook.com](mailto:alasdair.thichonov@outlook.com)
- Portfolio: [alxtikhonov.github.io](https://alxtikhonov.github.io/)
- Medium: [@alasdair.thichonov](https://medium.com/@alasdair.thichonov)
