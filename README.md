 AetherGPU Scheduler — Multi-Tenant AI Training & Preemptive Job Scheduler

Bid2Build Contest Submission — Slot #20 · Round 3  
Participant:Prajanya (`4MT24CS075` · CSE, Semester 5 · MITE)

---

 1. Problem Statement
Enterprise AI research labs and cloud GPU providers share expensive multi-node accelerator clusters across dozens of teams running massive distributed training jobs alongside interactive inference workloads. Training jobs require gang-scheduled NVLink locality and suffer heavy loss if terminated without state preservation, while latency-critical inference bursts require immediate accelerator capacity and strict multi-tenant fair-share quota enforcement.

---

2. Solution Overview
AetherGPU Scheduler is a browser-based cluster orchestration and telemetry console simulating a 32-GPU heterogeneous cluster (`2 × NVIDIA H100 80GB SXM5` nodes + `2 × NVIDIA A100 80GB SXM4` nodes). It solves accelerator contention through:
- Topology-Aware Gang Placement: Allocates contiguous intra-node NVLink slots for multi-GPU training jobs (`≤ 8 GPUs`) and coordinated multi-node blocks (`16 GPUs`) to preserve high-bandwidth interconnect locality.
- Checkpoint-Backed Preemption: Automatically snapshots active progress (`Ckpt %`) and preempts lower-priority workloads (`P1 Prod Training` / `P2 Spot R&D`) whenever high-priority inference bursts (`P0 Critical Inference`) arrive, resuming paused jobs seamlessly once GPUs free up.
  Multi-Tenant Fair-Share Enforcement: Enforces per-team GPU quotas across `Core-LLM` (14 GPUs), `Search-Serving` (10 GPUs), and `Vision-Lab` (8 GPUs) with live utilization tracking.

---

3. Key Features
- **32-GPU Live Topology Grid:** Visualizes all 4 physical nodes (`NODE-01` to `NODE-04`), NVLink bandwidth (`900 GB/s` H100, `600 GB/s` A100), and real-time job assignments color-coded by priority class (`P0`, `P1`, `P2`).
- Interactive Workload Submission: Dispatch custom jobs with configurable workload name, tenant team, priority level, gang GPU count (`1`, `2`, `4`, `8`, or `16` GPUs), and execution duration.
- Inference Burst Stress Test: One-click `Trigger Inference Burst` button injects a high-priority `P0` serving workload to demonstrate live preemption, checkpointing, and automatic re-queuing.
- Real-Time Telemetry & Decision Stream: Tracks cluster utilization %, NVLink locality score, preemption count, estimated cluster power draw (`kW`), hourly burn rate (`$/hr`), and a live scheduler event log.

---

 4. Tech Stack
- Frontend: HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+)
- Typography: Inter & JetBrains Mono (Google Fonts)
- Deployment: Static single-file architecture (`index.html`) hosted on Vercel

---

 5. How to Run Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser, or launch with VS Code **Live Server** on `http://localhost:5500`.
3. Use **Pause/Resume Tick**, **Trigger Inference Burst**, or the **Submit Multi-Tenant Workload** form to test scheduling and preemption behavior.

---

6. Deployment & Submission Links
- Live Vercel URL: `https://<your-project-name>.vercel.app`
- GitHub Repository: `https://github.com/<your-username>/<your-repo-name>`
- Preview Screenshot: `screenshot.png` (included in repository root)

---

7. Disclosures
- External CDNs: Uses Tailwind CSS CDN and Google Fonts for styling and typography; all scheduling, topology placement, quota accounting, and preemption logic runs client-side in Vanilla JavaScript.
- AI Assistance: Built with AI-assisted code generation and structured for the Bid2Build Round 3 rapid prototyping window.
