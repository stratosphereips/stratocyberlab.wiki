# Common Issues & Fixes

> This page collects the most frequent problems students hit when installing or running the local SCL cyber range, plus short, beginner-friendly fixes.

---

## 🧭 Quick Start (Windows, macOS, Linux) {#quick-start}

**The 3 commands you need after installing Docker and Git:**
```bash
git clone https://github.com/stratosphereips/stratocyberlab.git
cd stratocyberlab
docker compose up
```

> Tip (Windows): You **don’t** need to install an extra Ubuntu in WSL unless you choose the Linux/WSL path specifically. If you use Docker Desktop on Windows, just follow the Windows guide.

---

## ❗ “Configuration files not provided” right after clone {#config-files-not-provided}

This almost always means you ran Docker from the **wrong folder**. Run:
```bash
cd stratocyberlab
```
Then retry your compose command.

---

## 🐳 Docker Desktop error / Engine not running {#engine-not-running}

If `docker compose ...` fails with messages about the engine/API (e.g., `500 Internal Server Error ... _ping`), do this:

1. **Restart Docker Desktop** (give it a minute to fully start).
2. Verify Docker works independently:
   ```bash
   docker run hello-world
   ```
   You should see “Hello from Docker!” if the local Docker install is healthy.

---

## 🔁 Hackerlab container keeps restarting or “dies” {#hackerlab-restarting}

### Most common root cause on Windows: **line endings (CRLF vs LF)**
Windows Git can convert line endings to CRLF, which breaks startup scripts inside containers (e.g., `exec /root/.start-container.sh: no such file or directory` or exit code **255** during copy). The fix:

1. **Set Git to use LF**:
   ```bash
   git config --global core.autocrlf false
   git config --global core.eol lf
   ```
2. **Delete your cloned folder and re-clone** the repo (this is necessary so files are checked out with LF).
3. Rebuild and start:
   ```bash
   docker compose build
   docker compose up
   ```

> Symptoms you might see:
> - `exec /root/.start-container.sh: no such file or directory` (almost always line endings on Windows).
> - Exit code **255** on file copy during build/run on Windows.

If the container still loops after fixing line endings, try forcing a clean rebuild:
```bash
docker compose up --build --force-recreate
```

---

## 🧷 “pull access denied” for `scl-dashboard` or similar {#pull-access-denied}

Seeing `Warning pull access denied ... repository does not exist` during `docker compose pull` is **expected** for images we build locally. You can ignore it and continue with `docker compose up`.

If your antivirus blocks package downloads (e.g., Avast flagging `deb.debian.org`), whitelist it or temporarily pause the AV during the build.

---

## 🌐 Dashboard error: “No such file or directory: ‘/challenges’” {#missing-challenges}

If logs for **scl-dashboard** mention:
```
FileNotFoundError: [Errno 2] No such file or directory: '/challenges'
```
it means the dashboard doesn’t see the **/challenges** directory (a volume mount). Rebuild the affected services and start them again:
```bash
docker compose build hackerlab dashboard
docker compose up
```

---

## 🔌 Port already in use (e.g., port 2223) {#port-conflict}

If a container refuses to start and logs/hints suggest a port is busy, stop the program that’s using the port and retry. One common case is a local process occupying **2223**, which SCL needs.

---

## 🧪 How to check container status & logs {#check-logs}

If something “looks stuck,” verifying the logs usually points to the root cause:

```bash
docker container ps -a        # list containers
docker logs <container-name>  # show logs
```

You can also sanity-check in a browser: open **http://127.0.0.1:80** (when running) to see if the dashboard responds.

---

## 🪟 Windows vs. WSL vs. Linux vs. macOS — what should I use? {#which-os}

- **Windows (simplest path)**: Install **Docker Desktop** and follow the **Windows 11** wiki. You **do not** need to also install Ubuntu in WSL unless you intentionally choose the Linux/WSL route.
- **WSL route**: If you prefer WSL/Linux tooling, then follow the **Linux** wiki guide instead of the Windows one. Don’t mix steps.
- **macOS (Apple Silicon OK)**: Docker Desktop on macOS works; if containers stop “gracefully” immediately, check logs as above.

---

## 🧩 “docker compose” not found (Linux/Kali) {#compose-missing}

On modern Docker, **Compose v2** is included as the `docker compose` subcommand. If your distro is older (common on Kali), you may need to install the Compose plugin or update Docker.

---

## 🧰 Do I need a Kali VM / .ova / .vdi? {#no-vm-needed}

No. SCL **does not** ship virtual machines (`.ova`, `.vdi`). Everything runs via Docker. You only need Docker + Git.

---

## 🛰️ Do remote students need external network access? {#remote-access}

No extra external access is required beyond running SCL locally. The **Hackerlab** container is your “source machine” for challenges; use **Open terminal in the lab** (SSH into the container) and look for the test flag inside the container.

---

## 🧹 When in doubt, clean & rebuild {#clean-rebuild}

If you changed line endings or suspect a stale build, a full clean often helps:

1. Stop and remove containers/images (from Docker Desktop or CLI).
2. Re-clone the repo after fixing Git line endings (Windows).
3. Rebuild without cache:
   ```bash
   docker compose build --no-cache
   docker compose up
   ```

---

## 🧑‍💻 Beginner tips & common pitfalls {#beginner-tips}

- Always **run commands from the project folder** (`cd stratocyberlab`). Skipping this triggers confusing “config not provided” errors.
- Don’t mix **Windows** and **Linux/WSL** instructions. Pick one path and stick to that wiki.
- On Windows, fix **Git line endings** first, then **re-clone** before rebuilding.
- If Docker seems broken, test with:
  ```bash
  docker run hello-world
  ```
  to separate “Docker is broken” vs. “SCL setup problem.”

---

## 🆘 Still stuck? {#help}

- Re-read the OS-specific wiki page you’re following and compare each step to your logs.
- When asking for help, include:
  - OS (Windows/macOS/Linux), CPU (Intel/AMD/Apple Silicon), Docker version  
  - Exact command you ran and **full** error text/log  
  - A screenshot of Docker Desktop **containers** view

---

### Link students directly to a fix

- Engine not running → `#engine-not-running`  
- Windows line endings / “start-container.sh: no such file or directory” → `#hackerlab-restarting`  
- “pull access denied” during `compose pull` → `#pull-access-denied`  
- Missing `/challenges` in dashboard logs → `#missing-challenges`  
- Compose not found on Kali → `#compose-missing`  
- Windows vs WSL confusion → `#which-os`  
- Need clean rebuild → `#clean-rebuild`

---

**Thank you to everyone who shared fixes and screenshots in the `scl-troubleshooting` channel — this page distills those solutions so the next student can get hacking faster.**