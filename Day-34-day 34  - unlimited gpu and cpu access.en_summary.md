# Day 34 day 34    unlimited gpu and cpu access.en

*Summary generated from transcript*

---

# Video Summary: Day 34 - Unlimited GPU and CPU Access (Lambda Cloud for ML Trading)

## Overview
This video (Day 34 of an algorithmic trading education series) focuses on overcoming compute bottlenecks in training **evolutionary algorithms** for machine learning-based trading strategies. The creator shares their journey from 2-week local training times (reduced to 24 hours via optimizations) to **5 hours on cloud hardware**, enabling rapid testing of 10-15 ideas. Emphasis is on **Lambda Cloud** (GPU/CPU cloud service) as a cost-effective alternative to buying expensive hardware ($15K-$40K). Not affiliated; demo includes full setup tutorial, file management, and best practices. Goal: Democratize Wall Street-level compute power for retail quants.

## Key Concepts & Technical Details
- **Trading/ML Context**: 
  - Evolutionary algorithms (genetic algorithms or similar) for optimizing trading strategies.
  - Compute-intensive: Local MacBook (14 CPUs) took **24 hours** per run; cloud instance (240 CPUs) reduced to **5 hours**.
  - No specific trading strategies/algos detailed beyond this; video prioritizes infrastructure to accelerate iteration on "ideas" (e.g., parameter tweaks, new models).
- **Hardware Scaling**:
  - Lambda offers latest NVIDIA GPUs (A100 8x, H100, upcoming Blackwell) and high-core CPUs.
  - Example: **8x A100 GPU instance** (~$14/hr total: $1.79/hr per GPU × 8); CPU-focused for speaker's workload.
  - Iteration speedup: From 1 idea/day to multiple/day, treating compute as "investment in faster data."
- **No Mathematical/Statistical Formulas**: Purely infrastructure-focused; assumes viewer has ML code ready (e.g., Python scripts like `python run.py`).
- **Cloud vs. Local**:
  | Aspect | Local MacBook | Lambda Cloud Example |
  |--------|---------------|----------------------|
  | CPUs   | 14            | 240                  |
  | Train Time | 24h        | 5h                   |
  | Cost    | Free (but slow) | ~$25/run (5h × $5/hr equiv.) |

## Development Tips & Best Practices
- **Cost Optimization**:
  - Launch expensive instances only when ready; **turn off immediately after runs** to avoid idle charges (billed per minute once green).
  - Compare: 2 days on cheap/slow vs. 8 hours on fast/expensive—calculate total $ and time value.
  - Use persistent **file systems** to store code/results across sessions (no re-upload).
- **Security**:
  - **Firewall**: Restrict to your IP only (via Lambda dashboard)—prevents attacks despite public IP exposure.
  - SSH key: Store .pem securely (e.g., "Do Not Delete" folder); run `chmod 600 /path/to/key.pem` to secure permissions.
  - Never share IP or key publicly.
- **File Transfer**:
  - **SCP Upload**: `scp -i /path/to/key.pem -r /local/folder ubuntu@IP:/remote/path/`
  - **SCP Download**: `scp -i /path/to/key.pem -r ubuntu@IP:/remote/results/ /local/destination/`
  - Pitfall: Large data takes minutes; use for one-off transfers.
- **Workflow Efficiency**:
  - Navigate via `ls`, `cd` in terminal; run code directly (e.g., `cd GE_Oct30; python run.py`).
  - **Preferred Method**: VS Code/Cursor **Remote SSH** extension—edit/run code seamlessly as if local (full file tree sync).
  - Avoid constant uptime; restart instances as needed.
- **Common Pitfalls**:
  - "File system" confused speaker—it's just a **persistent folder** for code/data.
  - Don't launch until code ready (5-10 min setup + immediate billing).
  - Hardware evolves fast (NVIDIA drops new chips); cloud > buying (no maintenance/upgrades).

## Tools & Technologies
- **Primary Platform**: **Lambda Cloud** (lambdalabs.com/cloud) – On-demand GPUs/CPUs (A100, H100, CPUs up to 240+ cores).
  - Sign-up: Easy; select instance (e.g., 8x A100), region, file system, SSH key.
- **Access/Dev Tools**:
  - **SSH**: Core connection (`ssh -i /path/to/key.pem ubuntu@IP`).
  - **SCP**: Secure file copy (recursive `-r` flag).
  - **VS Code/Cursor**: **Remote - SSH** extension (install via marketplace; add host with SSH command).
- **Alternatives Mentioned**:
  - Tiny Box Pro/Lambda workstations: $15K-$40K hardware (better than DIY PC but bulky/expensive).
  - Local VPS (from prior videos): Simpler but less power.
- **Environments**: Ubuntu instances; Python for ML runs (assumed).

## Actionable Insights
1. **Sign Up & Launch**:
   - Go to Lambda Cloud > GPU Cloud > Launch Instance.
   - Pick hardware (e.g., 8x A100 or high-CPU).
   - Create/select **file system** (name simply, e.g., "GE_Oct30").
   - Add/download SSH key (.pem); secure with `chmod 600`.
   - Launch → Wait for green status (5-10 min).
2. **Connect**:
   - Terminal: `ssh -i ~/Desktop/DoNotDelete/key.pem ubuntu@xxx.xxx.xxx.xxx`
3. **Upload Code** (First Time):
   - `scp -i key.pem -r ~/local_ml_folder ubuntu@IP:/`
   - `cd /your_folder; python run.py`
4. **Download Results**:
   - `scp -i key.pem -r ubuntu@IP:/results/ ~/Downloads/`
5. **Pro Workflow**:
   - Install Remote SSH in Cursor/VS Code.
   - Add new SSH host (paste `ssh -i ... ubuntu@IP`).
   - Edit/run code directly; auto-syncs.
6. **Firewall**: Dashboard > Firewall > Add your IP (find via `curl ifconfig.me`).
7. **Test**: Run short jobs first; monitor via Lambda dashboard.

## Important Notes & Warnings
- **Costs/Risks**: Expensive ($1.79+/hr per GPU; scales linearly). **Shut down after use**—idle = burning cash. No refunds; per-minute billing post-setup.
- **Limitations**: Speaker not hardware expert; research via "ask GPT" for spec comparisons. CPU vs. GPU: Pick based on workload (CPUs for his evo-algo).
- **Edge Cases**:
  - IP changes? Update firewall.
  - Key lost? Can't access—backup securely.
  - Large files: SCP slow; use for code/results only.
  - Not 24/7? Cloud ideal over buying (hardware obsoletes fast).
- **Philosophy**: Levels field—"Wall Street uses cloud too." Test ideas cheap (~$100s/week) before hardware commit. Speaker ecstatic; shares for community scaling.