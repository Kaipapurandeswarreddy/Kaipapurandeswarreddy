<div align="center">
  <img src="./assets/banner.svg" alt="Kaipa Purandeswar Reddy — Backend & Systems Engineer" width="100%" />
</div>

<br/>

```text
profile
  name       : Kaipa Purandeswar Reddy
  role       : Backend & Systems Engineer  |  Applied AI
  education  : B.Tech, CSE (Data Science) — Final Year (4-2), Class of 2027
  college    : Santhiram Engineering College (Autonomous), Nandyal, AP
  location   : India
  email      : purandeswarreddykaipa@gmail.com
  open_to    : Backend, Full-Stack & Applied AI Roles / Internships
```

---

### I. Flagship Project — Ambigo

*Emergency ambulance dispatch platform spanning a Go backend, PostgreSQL 18, three Flutter apps (`user`, `driver`, `admin`), and two React 19 portals (`hospital`, `ops`).*

| Layer | Responsibility |
| :--- | :--- |
| **Go Backend & Dispatch** | Uber H3 (Res-9) spatial matching, atomic CAS driver assignment (`WHERE status = 'SEARCHING'`), async 10-worker EventBus |
| **Realtime & Voice** | Embedded Centrifuge v0.40.1 WebSocket hub + legacy WS, low-egress delta sync, LiveKit / CallKit emergency triage calls |
| **Financial & Security** | Transactional webhook idempotency (`processed_events`), ledgerized wallet transactions, 8-role RBAC, HS256 JWT + SHA-256 refresh rotation, Cloudflare `X-Origin-Secret` |
| **Infra & Reliability** | VPC-only Cloud SQL (7-day PITR), `sony/gobreaker` circuit breakers (Haversine fallback), 13 Terraform IaC files, non-root containers |
| **Testing & Benchmarks** | 25 Go test suites (unit, Postgres concurrency, multi-role E2E), GitHub Actions + Cloud Build gates, k6 + Grafana Cloud load sweeps |

**Measured under k6 + Grafana Cloud:** Fixed a histogram bucket artifact (`950 ms` → true **`53.66 ms` mean dispatch latency**, `115/115` assignments under `100 ms`). Sustained **`100.0%` functional checks and `0` EventBus/WS message drops** across all `21 × 60s` repeated runs (`1 vCPU / 512 MiB` and `2 vCPU / 1 GiB`). On 20s bursts, `2 vCPU / 1 GiB` held `80 VUs` at `134.0 ms` p95 *(single shared-host benchmark with stubbed external APIs — conservative lower bound for local DB contention).*

#### Architecture Sketch

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#161b22', 'primaryTextColor': '#e6edf3', 'primaryBorderColor': '#8b949e', 'lineColor': '#8b949e', 'secondaryColor': '#0d1117', 'tertiaryColor': '#0d1117', 'fontFamily': 'Courier New, monospace' }}}%%
flowchart LR
    Clients["Flutter Apps\n(User · Driver · Admin)"] --> CF["Cloudflare Edge\n(Strict TLS · Origin Secret)"]
    Portals["React 19 Portals\n(Hospital · Ops)"] --> CF
    CF --> CR["Cloud Run: ambigo-backend (Go)\nREST · Centrifuge WS · H3 · EventBus"]
    CR --> DB[("Cloud SQL\nPostgreSQL 18 (VPC-only)")]
    CR --> Ext["External Services\nLiveKit · Razorpay / Zwitch\nGoogle Routes · FCM / SMS"]
    CR --> Obs["Observability\nPrometheus · zerolog · Grafana"]
```

---

### II. Open Source — [InVesalius 3](https://github.com/invesalius/invesalius3)

*Contributor to InVesalius, an open-source 3D medical imaging reconstruction toolkit — **17 PRs** (`8 merged`, `3 open`, `4 issues filed`).*

| PR | Status | Note |
| :--- | :---: | :--- |
| [**#1291**](https://github.com/invesalius/invesalius3/pull/1291) | Open | **Surface Texture Export from Volume Rendering (OBJ/VRML)** — `+2,153 / -30` lines porting raycasting texture baking into native **Rust (`invesalius_rs`)**, 5000×5000 PNG atlas, barycentric UVs, thread-safe wxPython progress dialog |
| [**#1256**](https://github.com/invesalius/invesalius3/pull/1256) | Merged | Fixed polygon misalignment in 3D mask editor |
| [**#1216**](https://github.com/invesalius/invesalius3/pull/1216) | Merged | Added user-configurable Landmark and Fiducial marker shapes in navigation |
| [**#1231**](https://github.com/invesalius/invesalius3/pull/1231) · [**#1211**](https://github.com/invesalius/invesalius3/pull/1211) · [**#1207**](https://github.com/invesalius/invesalius3/pull/1207) | Merged | Data panel overlay fix, surface color `KeyError -1` fix, and `MarkerVisualizer` cleanup |
| [**#1172**](https://github.com/invesalius/invesalius3/pull/1172) · [**#1171**](https://github.com/invesalius/invesalius3/pull/1171) · [**#1139**](https://github.com/invesalius/invesalius3/pull/1139) | Merged | Windows window-minimization bug, empty surface `UnboundLocalError`, offline CI DICOM test skip |

[All PRs by `Kaipapurandeswarreddy` →](https://github.com/invesalius/invesalius3/pulls?q=is%3Apr+author%3AKaipapurandeswarreddy)  ·  [GSoC 2026 Proposal (`Gsoc_idea`) →](https://github.com/Kaipapurandeswarreddy/Gsoc_idea)

---

### III. Research, Competitions & Awards

| Work | Recognition | Notes |
| :--- | :--- | :--- |
| [**Zindi — Kenya Clinical Reasoning Challenge**](https://zindi.world/users/purandeswar/competitions/portfolio) | **Rank 33 / 439 (Top 7.5%)** | Fine-tuned `Qwen/Qwen2.5-0.5B-Instruct` with 4-bit QLoRA (`BitsAndBytes`, `trl`, PyTorch AMP) on clinical vignettes; merged weights published on [Kaggle](https://www.kaggle.com/datasets/purandeswarreddy/qwen2-5-clinical-finetuned) *(Apr–Jun 2025)* |
| [**BrainTumorSeg — IEEE & Datavalley Hackathon**](https://github.com/Kaipapurandeswarreddy/BrainTumorseg) | **1st Prize** | 3D **MONAI `SegResNet`** on BraTS 2021 (1,251 MRI scans, 1,000/251 split, Val Dice `0.785`), Gradio slice viewer, volume calc (cm³), Gemini Flash clinical summaries *(Feb 2026)* |
| **IIT Tirupati (IITTNiF) — PNT Lab Internship** | **Research Intern** | *Data-Driven GNSS Trustworthiness Modeling* on GSDC 2023 raw logs: bitmask filtering, `tsfresh` features, `RobustScaler` + L2 trust score, PyTorch GRU early-warning pipeline *(Dec 2025 – Feb 2026)* |

---

### IV. Technical Stack

| Domain | Tools |
| :--- | :--- |
| **Systems & Backend** | `Go` · `Python` · `Rust (bindings)` · `PostgreSQL 18` · `Uber H3` · `Centrifuge` · `REST / WebSockets` |
| **Cloud & Infrastructure** | `GCP Cloud Run` · `Cloud SQL` · `Terraform` · `Docker` · `GitHub Actions` · `Cloud Build` · `Cloudflare` |
| **Observability & Testing** | `k6` · `Prometheus` · `Grafana Cloud` · `zerolog` · `Go integration & E2E tests` |
| **Clients** | `Flutter / Dart` · `React 19` · `TypeScript` · `LiveKit / CallKit` |
| **AI / ML** | `PyTorch` · `MONAI` · `Hugging Face` · `QLoRA` · `tsfresh` · `Gemini API` |

---

### V. Core Focus Areas

| Backend Systems | Cloud & Reliability | Open Source | Applied AI |
| :--- | :--- | :--- | :--- |
| Go services, concurrency control, event-driven dispatch, ledgerized payments | Cloud Run, Cloud SQL, Terraform IaC, CI/CD gates, k6 + Grafana | Medical imaging (`InVesalius 3`), Python/Rust interop, wxPython | 3D segmentation (MONAI), QLoRA LLM fine-tuning, time-series ML |

---

### VI. Now

- Final-semester B.Tech CSE (Data Science) student seeking **Backend, Full-Stack, or Applied AI** roles & internships (2027 grad).
- Hardening **Ambigo** toward isolated managed-DB load benchmarks, staging parity, and horizontal Redis scale-out.
- Following up on open **InVesalius 3** Rust texture-export PR [`#1291`](https://github.com/invesalius/invesalius3/pull/1291).

---

### VII. Verified Record

<div align="center">
  <img src="https://img.shields.io/badge/Zindi-Rank_33%2F439_(Top_7.5%25)-1f2937?style=flat-square&labelColor=0d1117" alt="Zindi Top 7.5%" />
  <img src="https://img.shields.io/badge/IEEE_%26_Datavalley-1st_Prize-1f2937?style=flat-square&labelColor=0d1117" alt="Hackathon 1st Prize" />
  <img src="https://img.shields.io/badge/IIT_Tirupati_(IITTNiF)-PNT_Lab_Intern-1f2937?style=flat-square&labelColor=0d1117" alt="IITTNiF Intern" />
  <img src="https://img.shields.io/badge/InVesalius_3-8_Merged_PRs-1f2937?style=flat-square&labelColor=0d1117" alt="InVesalius 8 Merged PRs" />
</div>

---

### VIII. Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Kaipapurandeswarreddy&background=0D1117&border=30363D&stroke=30363D&ring=94A3B8&fire=E2E8F0&currStreakNum=F1F5F9&sideNums=CBD5E1&currStreakLabel=94A3B8&sideLabels=94A3B8&dates=64748B&hide_border=false" alt="GitHub Streak" />
</div>

---

### IX. Connect

<div align="center">
  <a href="mailto:purandeswarreddykaipa@gmail.com">Email</a>  ·  
  <a href="https://www.linkedin.com/in/kaipa-purandeswar-reddy-3718a232a/">LinkedIn</a>  ·  
  <a href="https://github.com/Kaipapurandeswarreddy">GitHub</a>  ·  
  <a href="https://zindi.world/users/purandeswar/competitions/portfolio">Zindi</a>  ·  
  <a href="https://www.kaggle.com/datasets/purandeswarreddy/qwen2-5-clinical-finetuned">Kaggle</a>
</div>

<br/>

<div align="center">
  <sub><i>purandeswarreddykaipa@gmail.com  —  Open to collaborating on Go/Python backend systems, real-time infrastructure, open-source medical imaging, and applied AI.</i></sub>
</div>
