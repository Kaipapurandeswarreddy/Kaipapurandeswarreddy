<div align="center">
  <img src="./assets/banner.svg" alt="Kaipa Purandeswar Reddy — Backend & Systems Engineer" width="100%" />
</div>

<br/>

```python
engineer = {
    "name": "Kaipa Purandeswar Reddy",
    "role": "Backend & Systems Engineer | Applied AI",
    "education": "B.Tech CSE (Data Science), Final Year (4-2) — India",
    "location": "India",

    "highlights": {
        "flagship":     "Ambigo — Emergency dispatch platform (Go, Postgres 18, H3, Centrifuge, Terraform)",
        "open_source":  "InVesalius 3 — 8 merged PRs + open Rust 3D texture export PR (#1291)",
        "competition":  "Zindi Kenya Clinical Reasoning Challenge — Rank 33 / 439 (Top 7.5%)",
        "hackathon":    "1st Prize — IEEE & Datavalley ML/DL Hackathon (BrainTumorSeg, BraTS 2021)",
        "research":     "PNT Lab Intern — IIT Tirupati (IITTNiF), GNSS signal trustworthiness",
    },

    "stack": {
        "systems":  ["Go", "Python", "Rust (bindings)", "PostgreSQL 18", "Uber H3", "Centrifuge"],
        "cloud":    ["GCP Cloud Run", "Cloud SQL", "Terraform", "Docker", "GitHub Actions", "Cloudflare"],
        "clients":  ["Flutter / Dart", "React 19", "TypeScript", "LiveKit"],
        "ai_ml":    ["PyTorch", "MONAI", "Hugging Face", "QLoRA", "tsfresh", "Gemini API"],
    },

    "open_to": "Remote Backend / Platform / AI Systems Roles & 6-Month Internships (Available Jan 2027)",
}
```

---

### Flagship Project — Ambigo (Emergency Ambulance Dispatch Platform) &nbsp;|&nbsp; [Read the Deep Dive on Dev.to →](https://dev.to/kaipa_purandeswar_reddy/engineering-an-emergency-dispatch-backend-atomic-cas-histogram-lies-and-finding-the-breaking-28eg)

A production-oriented emergency dispatch platform spanning a Go backend, PostgreSQL 18, three Flutter apps (`user`, `driver`, `admin`), and two React 19 portals (`hospital`, `ops`).

**Live Apps, Portals & Codebases:**
- **Google Play Store**
  - [Ambigo User App](https://play.google.com/store/apps/details?id=in.ambigo.user)
  - [Ambigo Driver App](https://play.google.com/store/apps/details?id=in.ambigo.driver)
  - [Ambigo Admin App](https://play.google.com/store/apps/details?id=in.ambigo.admin)
- **Web Portals**
  - [Hospital Portal (`hospital.ambigo.in`)](https://hospital.ambigo.in)
  - [Ops Console (`ops.ambigo.in`)](https://ops.ambigo.in)
  - [Ops Console Repo](https://github.com/Kaipapurandeswarreddy/ops-console)
  - [Ambigo Web Repo](https://github.com/Kaipapurandeswarreddy/ambigo)
- **Backend & Mobile Repos**
  - [Go Backend](https://github.com/Kaipapurandeswarreddy/go-backend)
  - [User App](https://github.com/Kaipapurandeswarreddy/user-app)
  - [Driver App](https://github.com/Kaipapurandeswarreddy/driver-app)
  - [Admin App](https://github.com/Kaipapurandeswarreddy/admin-app)

| Layer | Engineering Responsibility |
| :--- | :--- |
| **Go Backend & Dispatch** | Uber H3 (Res-9) spatial matching, atomic CAS driver assignment (`WHERE status = 'SEARCHING'`), async 10-worker EventBus |
| **Realtime & Voice** | Embedded Centrifuge v0.40.1 WebSocket hub + legacy WS, low-egress delta sync, LiveKit / CallKit emergency triage calls |
| **Financial & Security** | Transactional webhook idempotency (`processed_events`), ledgerized wallet transactions, 8-role RBAC, HS256 JWT + SHA-256 refresh rotation, Cloudflare `X-Origin-Secret` |
| **Infra & Reliability** | VPC-only Cloud SQL (7-day PITR), `sony/gobreaker` circuit breakers (Haversine fallback), 13 Terraform IaC files, non-root containers |
| **Testing & Benchmarks** | 25 Go test suites (unit, Postgres concurrency, multi-role E2E), GitHub Actions + Cloud Build gates, k6 + Grafana Cloud load sweeps |

**Measured reliability & dispatch latency (k6 + Grafana Cloud):**
Fixed a histogram bucket artifact (`950 ms` → true **`53.66 ms` mean dispatch latency**, `115/115` assignments under `100 ms`). Sustained **`100.0%` functional checks and `0` EventBus/WS message drops** across all `21 × 60s` repeated runs (`1 vCPU / 512 MiB` and `2 vCPU / 1 GiB`). On 20s bursts, `2 vCPU / 1 GiB` held `80 VUs` at `134.0 ms` p95 *(single shared-host benchmark with stubbed external APIs; conservative lower bound for local DB contention).*

#### 🏗️ Architecture

```mermaid
flowchart LR
    Clients["Flutter Apps\n(User · Driver · Admin)"] --> CF["Cloudflare Edge\n(Strict TLS · Origin Secret)"]
    Portals["React 19 Portals\n(Hospital · Ops)"] --> CF
    CF --> CR["Cloud Run: ambigo-backend (Go)\nREST API · Centrifuge WS · H3 Matcher · EventBus"]
    CR --> DB[("Cloud SQL\nPostgreSQL 18 (VPC-only)")]
    CR --> Ext["External Services\nLiveKit · Razorpay/Zwitch\nGoogle Routes · FCM/SMS"]
    CR --> Obs["Observability\nPrometheus · zerolog · Grafana Cloud"]
```

---

### 🌍 Open Source — [InVesalius 3](https://github.com/invesalius/invesalius3) (3D Medical Imaging) &nbsp;|&nbsp; [Read the Deep Dive on Dev.to →](https://dev.to/kaipa_purandeswar_reddy/porting-3d-medical-volume-textures-to-rust-inside-a-legacy-pythonvtk-app-3e32)

Active contributor to **InVesalius**, an open-source 3D medical imaging reconstruction toolkit (`17` total PRs: **8 merged**, **3 open**, `4` issues filed).

| PR | Status | Summary |
| :--- | :---: | :--- |
| [**#1291**](https://github.com/invesalius/invesalius3/pull/1291) | Open | **Surface Texture Export from Volume Rendering (OBJ/VRML)** — `+2,153 / -30` lines porting raycasting texture baking into native **Rust (`invesalius_rs`)**, 5000×5000 PNG atlas, barycentric UVs, thread-safe wxPython progress dialog |
| [**#1256**](https://github.com/invesalius/invesalius3/pull/1256) | Merged | Fixed polygon misalignment in 3D mask editor |
| [**#1216**](https://github.com/invesalius/invesalius3/pull/1216) | Merged | Added user-configurable Landmark and Fiducial marker shapes in navigation |
| [**#1231**](https://github.com/invesalius/invesalius3/pull/1231) · [**#1211**](https://github.com/invesalius/invesalius3/pull/1211) · [**#1207**](https://github.com/invesalius/invesalius3/pull/1207) | Merged | UI/overlay fix, surface color `KeyError -1` fix, and `MarkerVisualizer` cleanup |
| [**#1172**](https://github.com/invesalius/invesalius3/pull/1172) · [**#1171**](https://github.com/invesalius/invesalius3/pull/1171) · [**#1139**](https://github.com/invesalius/invesalius3/pull/1139) | Merged | Windows window-minimization bug, empty surface `UnboundLocalError`, offline CI DICOM test skip |

[View all PRs by `Kaipapurandeswarreddy` →](https://github.com/invesalius/invesalius3/pulls?q=is%3Apr+author%3AKaipapurandeswarreddy) · [GSoC 2026 Proposal (`Gsoc_idea`) →](https://github.com/Kaipapurandeswarreddy/Gsoc_idea) · [Engineering Deep Dive (Dev.to) →](https://dev.to/kaipa_purandeswar_reddy/porting-3d-medical-volume-textures-to-rust-inside-a-legacy-pythonvtk-app-3e32)

---

### 🏆 Research, Competitions & Awards

| Work | Outcome | Stack & Highlights |
| :--- | :--- | :--- |
| [**Zindi — Kenya Clinical Reasoning Challenge**](https://zindi.world/users/purandeswar/competitions/portfolio) | **Rank 33 / 439 (Top 7.5%)** | Fine-tuned `Qwen/Qwen2.5-0.5B-Instruct` with 4-bit QLoRA (`BitsAndBytes`, `trl`, PyTorch AMP) on clinical vignettes *(Apr–Jun 2025)*<br/>• [Kaggle Model Weights](https://www.kaggle.com/datasets/purandeswarreddy/qwen2-5-clinical-finetuned)<br/>• [Zindi Certificate](https://zindi.world/users/purandeswar/competitions/portfolio) |
| [**BrainTumorSeg — IEEE & Datavalley Hackathon**](https://github.com/Kaipapurandeswarreddy/BrainTumorseg) | **1st Prize** | 3D **MONAI `SegResNet`** on BraTS 2021 (1,251 MRI scans, 1,000/251 split, Val Dice `0.785`), Gradio slice viewer, volume calc (cm³), Gemini Flash clinical summaries *(Feb 2026)*<br/>• [Hackathon Certificate](./assets/certificates/hackathon-braintumor.jpeg) |
| [**IIT Tirupati (IITTNiF) — STAR-PNT Internship**](https://github.com/Kaipapurandeswarreddy/gnss-trustworthiness) | **Research Intern** | *Data driven GNSS Trustworthiness Modelling* on GSDC 2023 raw logs (`finalgnss.ipynb`): bitmask filtering, `tsfresh` features, `RobustScaler` + L2 trust score, PyTorch GRU early-warning pipeline *(Dec 2025 – Feb 2026)*<br/>• [Internship Certificate (`IITTNIF/29/05/26/0161`)](./assets/certificates/iittnif-star-pnt.jpeg) |

---

### 🧰 Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=go,python,rust,dart,flutter,ts,react,postgres,docker,gcp,terraform,githubactions,git,cloudflare,pytorch,linux&perline=8&theme=dark" alt="Tech Stack Icons" />
  <br/><br/>
  <img src="https://img.shields.io/badge/Uber_H3-Spatial_Indexing-000000?style=flat-square" alt="Uber H3" />
  <img src="https://img.shields.io/badge/Centrifuge-Realtime_WS-2563eb?style=flat-square" alt="Centrifuge" />
  <img src="https://img.shields.io/badge/LiveKit-Voice_&_Calling-0ea5e9?style=flat-square" alt="LiveKit" />
  <img src="https://img.shields.io/badge/k6-Load_Testing-7d64ff?style=flat-square" alt="k6" />
  <img src="https://img.shields.io/badge/Grafana_Cloud-Observability-f46800?style=flat-square" alt="Grafana Cloud" />
  <img src="https://img.shields.io/badge/MONAI-3D_Medical_AI-0f766e?style=flat-square" alt="MONAI" />
  <img src="https://img.shields.io/badge/QLoRA-LLM_Fine--Tuning-f59e0b?style=flat-square" alt="QLoRA" />
</div>

---

### 🎯 Core Focus Areas

| Backend Systems | Cloud & Reliability | Open Source | Applied AI |
| :--- | :--- | :--- | :--- |
| Go services, concurrency control, event-driven dispatch, ledgerized payments | GCP Cloud Run, Cloud SQL, Terraform IaC, CI/CD gates, k6 + Grafana | Medical imaging (`InVesalius 3`), Python/Rust interop, wxPython | 3D segmentation (MONAI), QLoRA LLM fine-tuning, time-series ML |

---

### 🔭 Now

- Seeking **Remote Backend / Platform / AI Systems roles & 6-month internships** (available **Jan 2027**)
- Hardening **Ambigo** toward isolated managed-DB load benchmarks, staging parity, and horizontal Redis scale-out
- Following up on open **InVesalius 3** Rust texture-export PR [`#1291`](https://github.com/invesalius/invesalius3/pull/1291)

---

### 🏅 Verified Achievements

<div align="center">
  <img src="https://img.shields.io/badge/Zindi-Rank_33%2F439_(Top_7.5%25)-f59e0b?style=for-the-badge" alt="Zindi Top 7.5%" />
  <img src="https://img.shields.io/badge/IEEE_%26_Datavalley_Hackathon-1st_Prize-10b981?style=for-the-badge" alt="Hackathon 1st Prize" />
  <img src="https://img.shields.io/badge/IIT_Tirupati_(IITTNiF)-PNT_Lab_Intern-2563eb?style=for-the-badge" alt="IITTNiF Intern" />
  <img src="https://img.shields.io/badge/InVesalius_3-8_Merged_PRs-8b5cf6?style=for-the-badge" alt="InVesalius 8 Merged PRs" />
</div>

---

### 📊 GitHub Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Kaipapurandeswarreddy&theme=github-dark-blue&hide_border=true" alt="GitHub Streak" />
</div>

---

### 🤝 Let's Connect

<div align="center">
  <a href="https://www.linkedin.com/in/kaipa-purandeswar-reddy-3718a232a/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Kaipapurandeswarreddy">
    <img src="https://img.shields.io/badge/GitHub-Kaipapurandeswarreddy-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://zindi.world/users/purandeswar/competitions/portfolio">
    <img src="https://img.shields.io/badge/Zindi-Portfolio-f59e0b?style=for-the-badge" alt="Zindi" />
  </a>
  <a href="https://www.kaggle.com/datasets/purandeswarreddy/qwen2-5-clinical-finetuned">
    <img src="https://img.shields.io/badge/Kaggle-Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
  <a href="https://dev.to/kaipa_purandeswar_reddy">
    <img src="https://img.shields.io/badge/Dev.to-Blog-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" />
  </a>
</div>

<br/>

<div align="center">
  <sub><i>Open to collaborating on Go/Python backend systems, real-time infrastructure, open-source medical imaging, and applied AI.</i></sub>
</div>
