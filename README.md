<p align="center">
  <img src="docs/assets/banner.svg" alt="ai-interview — Obsidian Copper Banner" width="100%" />
</p>

# ai-interview

> **Duplicate Snapshot Notice:** This repository (`rohith45637/ai-interview`, `1` commit on `2026-08-21`) is an **earlier nested snapshot** of the AI 1-to-1 Interview platform. All application files are wrapped inside `ai-1-to-1-interview-fixed/`.
>
> For the active, canonical codebase (18 commits through `2026-09-08` with flat root layout and Vercel/ATS fixes), see **[`rohith45637/ai-1-to-1-interview`](https://github.com/rohith45637/ai-1-to-1-interview)**.

---

## Overview & Repository Layout

Because the original upload committed the outer folder `ai-1-to-1-interview-fixed/`, this repository previously had no `README.md` at the root level:

```text
ai-interview/
├── docs/assets/                        # Obsidian Copper banner, architecture, tech-card SVGs
├── .github/workflows/ci.yml            # CI targeting nested backend & frontend paths
├── .github/dependabot.yml              # Dependabot for nested pip, npm, and actions
├── SECURITY.md                         # Security reporting policy
└── ai-1-to-1-interview-fixed/
    ├── api/                            # Vercel serverless entrypoint (api/index.py)
    ├── backend/                        # FastAPI app, SQLAlchemy models, pytest suite
    ├── frontend/                       # React + Vite + Tailwind CSS UI
    ├── README.md                       # Original inner project README
    ├── requirements.txt
    └── vercel.json
```

---

## Key Features (Snapshot as of `2026-08-21`)

- **Dual Entry Modes:** Resume-based ATS analysis (`pypdf` / `python-docx`) and 20+ direct role mock interviews.
- **Interview Chamber:** Animated AI interviewer avatar, live webcam (`getUserMedia`), Web Speech API STT/TTS, and thinking-breather / skip controls.
- **6-Dimension STAR Evaluation:** Automated scoring and interview report generation stored via SQLAlchemy/SQLite.

---

## Tech Stack

<p align="center">
  <img src="docs/assets/tech-card.svg" alt="ai-interview — Verified Stack & Snapshot Status" width="100%" />
</p>

---

## Verified Architecture & Relationship

<p align="center">
  <img src="docs/assets/architecture.svg" alt="ai-interview — Nested Snapshot Architecture" width="100%" />
</p>

---

## Verification & Build Evidence

| Check | Scope | Observed Result |
| :--- | :--- | :--- |
| **Python Syntax** | Byte-level `ast.parse` across all `66` `.py` files under `ai-1-to-1-interview-fixed/` | **0 syntax errors** (note: `16` model/parser files carry a leading UTF-8 BOM `\ufeff`) |
| **Backend Tests** | `ai-1-to-1-interview-fixed/backend/tests/test_interview_system.py` | Not executed locally without nested venv; `pytest` collection in global Python failed on missing `pypdf` (see `staging/baseline/repo_ai-interview.md`) |

---

## Development Timeline (`git log`)

| Date | Commit | Author | Summary |
| :--- | :--- | :--- | :--- |
| `2026-08-21` | `ffa0829` | `Rohith` | Initial commit wrapping `ai-1-to-1-interview-fixed/` |

---

## Installation & Usage (Nested Paths)

```bash
# Backend
cd ai-1-to-1-interview-fixed/backend
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
python -m uvicorn app.main:app --reload --port 8000

# Frontend (new terminal)
cd ai-1-to-1-interview-fixed/frontend
npm ci
npm run dev
```

---

## Troubleshooting & Consolidation Recommendation

- **Root path confusion:** Commands must run inside `ai-1-to-1-interview-fixed/` rather than the repository root.
- **Consolidation:** Unless you specifically need the `2026-08-21` snapshot, keep `ai-interview` unpinned and archive it in favor of [`rohith45637/ai-1-to-1-interview`](https://github.com/rohith45637/ai-1-to-1-interview).

---

## Security Considerations

- See [SECURITY.md](SECURITY.md) for reporting vulnerabilities (`rohiithsaravanakumar@gmail.com`).
- Root `.gitignore` added to block `.env*`, `__pycache__/`, `*.db`, `node_modules/`, and `dist/`.
- CI and Dependabot are configured for the nested paths in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) and [`.github/dependabot.yml`](.github/dependabot.yml).

---

## Attribution

- Created by **Rohith S.** (`rohith45637`).
