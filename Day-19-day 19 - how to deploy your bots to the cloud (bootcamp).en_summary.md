# Day 19 day 19   how to deploy your bots to the cloud (bootcamp).en

*Summary generated from transcript*

---

# Day 19: How to Deploy Your Bots to the Cloud (Bootcamp) - Summary

## 1. Overview
This video provides a **step-by-step guide** for deploying algorithmic trading bots (algos) from local testing to a cloud VPS server. The instructor shares their personal journey from intimidation to game-changing deployment, emphasizing running bots 24/7 without local machine dependency. Focus is on setup using **Cherry Servers** (VPS provider), **VS Code Remote SSH** for seamless access, Python aliasing, and **GNU Screen** for running multiple bots persistently in detached sessions. No specific trading strategies or code are covered—purely infrastructure for production deployment. Ideal for transitioning from local testing to cloud execution.

## 2. Key Concepts & Technical Details
- **VPS Types**:
  - **Dedicated Server**: Exclusive resources (no sharing); recommended for reliability and paranoia-free operation (e.g., avoids potential slowdowns from other users).
  - **Shared Server**: Cheaper ($6–$25/month) but lower RAM (e.g., 1GB); suitable only for testing.
- **Server Specs Example** (Cherry Servers "Dedicated RAM 16"):
  - 16 GB RAM, 100 GB storage, 1 Gbps uplink.
  - Cost: ~**$45–$50/month** (monthly billing cheapest; hourly/daily options available).
- **Remote Access & Sessions**:
  - **Remote SSH**: Taps into server like local VS Code; uses primary IP, root username, server-provided password.
  - **GNU Screen**: Multiplexes terminals for running **multiple bots simultaneously** (e.g., 10–30 algos on one server).
    - Creates detached, persistent sessions: Bots run even after disconnecting.
    - Commands:
      - `screen -S <name>`: Create named screen.
      - `Ctrl+A` then `D`: Detach (keeps running in background).
      - `screen -ls`: List active screens.
      - `screen -r <name>`: Reattach to screen.
- **Python Execution**:
  - Default `python` may not exist; server has `python3`.
  - No formulas, stats, or trading algos discussed—focus on running existing `main.py`-style bot scripts.

## 3. Development Tips & Best Practices
- **Testing Workflow**:
  - Run bots **locally first** (e.g., VS Code) to catch errors quickly.
  - Deploy to cloud only when confident (production mode).
- **Coding & Server Tips**:
  - Create an **alos** (algos) folder structure: e.g., `/alos/test/main.py`.
  - Set **alias python=python3** for convenience: `alias python=python3` (persists in session).
  - Use **Ctrl+C** to kill running scripts in terminal.
  - Name screens uniquely (e.g., `main`, `new`, `3`) to avoid conflicts; duplicate names require full `screen -r` copy-paste.
  - Practice screen commands; use AI (e.g., ChatGPT) for troubleshooting.
- **Optimization**:
  - Multiple screens enable **high parallelism** (10–30 bots/server) without resource contention on dedicated VPS.
  - Choose **location** close to exchanges (e.g., Amsterdam for low latency; US users can pick flexibly).
- **Common Pitfalls**:
  - Forgetting password (save it—entered multiple times during SSH).
  - Using private IP (use **primary IP** only).
  - Typing `python` instead of `python3` (fix with alias).
  - Closing VS Code without detaching screens (bots keep running).

## 4. Tools & Technologies
- **VPS Providers**:
  - **Cherry Servers** (recommended; commoditized—alternatives: Vultr, Google Cloud).
  - Ubuntu OS (default choice).
- **Development Environment**:
  - **VS Code** with **Remote - SSH** extension (by Microsoft): Install via Extensions panel; enables full server file editing/terminal like local.
- **Server Tools**:
  - **GNU Screen**: For persistent multi-session management.
  - **Python 3**: Pre-installed; run bots via `python3 <script.py>`.
- **No APIs/data sources** or libraries mentioned—assumes pre-built bots.

## 5. Actionable Insights
### Step-by-Step Server Setup (Cherry Servers)
1. Sign up at **cherryservers.com** → **New Instance**.
2. Select **Dedicated** → **Cloud** → **RAM 16** (16GB RAM, 100GB storage, 1Gbps).
3. Pick **location** (e.g., Amsterdam), **Ubuntu** OS → **Pay & Deploy** (10–15 min provisioning).
4. Note: **Primary IP**, **root** username, **password** (private IP ignored).

### Connect via VS Code Remote SSH
1. Install **Remote - SSH** extension.
2. Restart VS Code → Bottom-left green remote indicator → **Connect to Host** → **Add New SSH Host**.
3. Enter: `root@<primary-IP>` → **Open** (new window prompts password).
4. Navigate: `cd alos/test`, `ls`, edit/run files like local.

### Alias Python & Run Bot
```
alias python=python3
python main.py  # Now works
```

### Deploy Multiple Bots with Screen
1. `screen -S main` → `cd alos/test` → `python main.py`.
2. Detach: **Ctrl+A** then **D**.
3. List: `screen -ls`.
4. Reattach: `screen -r main`.
5. Repeat for more: `screen -S new`, etc.
   - Example scripts: `main.py` (prints "Hey"), `new.py` ("new"), `3.py` ("three").

## 6. Important Notes & Warnings
- **Risks**: VPS is "always-on" but monitor for crashes (reattach screens to check). No security details—assumes basic root access is fine; consider SSH keys for production.
- **Limitations**:
  - Screens persist only until server reboot (not covered).
  - Shared VPS may slow under load (unconfirmed but paranoia-advised against).
  - Hourly/monthly billing; test short-term if unsure.
- **Edge Cases**:
  - Duplicate screen names: Harder to reattach (copy full `screen -r` line).
  - Provisioning delay: Wait 10–15 min post-deploy.
  - VS Code: Full close/reopen after extension install.
- **Cost**: ~$50/month negligible for 24/7 trading; scale RAM if needed (upgrade later).
- Instructor's Emphasis: **Mind-blowing for scalability**; questions welcome in community.