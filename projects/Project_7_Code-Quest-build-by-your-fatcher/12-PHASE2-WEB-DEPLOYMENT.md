---
layout: default
title: Phase 12 Move Code Quest to the web (single VPS)
parent: 9. Code-Quest-build-by-your-fatcher
nav_order: 12
---

# 12. Phase 2: Move Code Quest to the web (single VPS)

> **Goal:** a few invited people (Shubham, you and a couple of friends) open `https://quest.aalzar.in`, sign in with an emailed link, learn in the browser, and their progress is saved on the server.
> **Approach:** one small VPS, one `docker compose` file, three containers. No cloud-specific services.
> This replaces the Azure plan in [11-ONLINE-VERSION-DESIGN.md](11-ONLINE-VERSION-DESIGN.md) for now. AI stays deferred.

The local Docker version (`compose.yaml`) is unchanged. Shubham can keep using it while the web version is tested.

---

## 1. What was built

| Piece | File | What it does |
|---|---|---|
| **Web app** | `server.py` (`CQ_MODE=web`) | Serves the portal, checks sign-in, saves and loads progress, forwards "Run" to the runner. Has **no compilers**. |
| **Sign-in** | `store.py`, `mailer.py`, `manage.py` | Invite-only. A one-time **emailed link** signs you in; a session cookie keeps you signed in for 30 days. No passwords. |
| **Database** | SQLite file `/data/cq.db` | Learners, hashed sign-in tokens, sessions, saved progress, run counts. One file, easy to back up. |
| **Code runner** | `runners.py`, `runner_service.py`, `Dockerfile.runner` | A separate container that compiles and runs learners' code. **No network.** Talks to the web app only through a Unix socket. |
| **HTTPS + proxy** | `Caddyfile` | Caddy gets and renews the certificate automatically and is the only thing open to the internet. |
| **Deploy files** | `compose.prod.yaml`, `.env.example`, `deploy/` | One command starts everything. |
| **Checks** | `smoke_test.py` | Proves every language works and the safety limits hold. |

```mermaid
flowchart LR
    B[Browser] -->|HTTPS 443| C[Caddy]
    C -->|HTTP, private network| W[web: portal, sign-in, progress]
    W -->|SQLite| D[(cq_data volume)]
    W -->|Unix socket| R[runner: compilers, no network]
    R -.runs as unprivileged user.-> P[learner's program]
```

### How a "Run" works
1. The browser sends the code to `web` (needs a valid session; limited to 20 runs a minute per learner).
2. `web` sends it over the Unix socket to `runner`. At most **2 programs run at once**; others wait up to 25 seconds, then the learner sees "runner is busy".
3. `runner` writes the code to a fresh temporary folder and runs it **as the unprivileged `sandbox` user** with these limits: 10 s of time (30 to 120 s to compile), 768 MB of memory for Python/C++/Lua, 256 processes, small output and file sizes, no network. Everything is killed and the folder deleted afterwards.

### Sign-in flow
1. You (the admin) run `manage.py invite someone@example.com --name Name`. The tool prints a link and, if email is set up, emails it.
2. They open the link and press **Sign in** (a button, so email scanners cannot use up the one-time link by opening it).
3. Next time, they type their email on the sign-in page and get a fresh link (valid 20 minutes). Unknown emails get the same answer, so strangers cannot find out who is invited.

### What is saved
Progress (XP, streak, finished lessons, steps ticked) is saved in the browser **and** on the server. If Shubham uses the laptop and a phone, both see the same progress. Merge rule if both changed: finished lessons are combined and the higher XP wins.

---

## 2. Before you start (checklist)

- [ ] The domain `aalzar.in` at GoDaddy, and you can edit its DNS.
- [ ] A VPS: **2 vCPU, 4 GB RAM, 40 GB disk, Ubuntu 24.04 LTS** (or 22.04). Avoid 1 GB machines: the C#, Java and C++ compilers need memory. Check the provider's current price; this size is normally within a $10 to $25 a month budget at budget providers. Choose a region near you (Mumbai or Singapore for India).
- [ ] An email sending option (optional, see step 6). Without it you send the links by WhatsApp yourself.
- [ ] A computer with SSH (Windows 10/11 PowerShell has it).
- [ ] About 1 to 2 hours.

---

## 3. Step by step

### Step 1. Create the server
Create the VPS with Ubuntu 24.04. Add your **SSH public key** when asked (create one on Windows with `ssh-keygen -t ed25519` in PowerShell; the public key is the `.pub` file). Note the server's **public IPv4 address**, for example `203.0.113.10`.

Log in: `ssh root@203.0.113.10`

### Step 2. Point GoDaddy at the server
In GoDaddy: **My Products > Domains > aalzar.in > DNS > Add New Record** (wording may differ a little).

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `quest` | your VPS IPv4 | shortest offered (600 seconds, or 1/2 hour) |

Do not add other records for `quest`. Check from your PC (can take a few minutes):

```
nslookup quest.aalzar.in
```
It must show your VPS IP **before** you start the containers, otherwise HTTPS cannot be issued.

### Step 3. Basic server security (once)
Copy the project to the server (step 5 shows how), then:

```
sh /opt/codequest/deploy/harden-vps.sh
```
This updates the system, turns on a firewall that allows only SSH (22), 80 and 443, installs `fail2ban` and automatic security updates, and installs Docker.

### Step 4. Make SSH safer
1. Create a normal user and give it Docker access: `adduser deploy && usermod -aG sudo,docker deploy`
2. Copy your key to that user: `rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy`
3. In a **second** terminal confirm `ssh deploy@YOUR_IP` works.
4. Then turn off password and root login: edit `/etc/ssh/sshd_config` so it contains `PasswordAuthentication no` and `PermitRootLogin no`, then `systemctl restart ssh`.

### Step 5. Put the code on the server
Easiest: from your PC, in the folder that contains the project zip:

```
scp codequest.zip deploy@YOUR_IP:/tmp/
ssh deploy@YOUR_IP
sudo mkdir -p /opt && cd /opt && sudo unzip /tmp/codequest.zip && sudo chown -R deploy:deploy /opt/codequest
```
(Better later: keep it in a private GitHub repo and `git pull` on the server to update.)

### Step 6. Configure
```
cd /opt/codequest
cp .env.example .env
nano .env
```
Set `DOMAIN=quest.aalzar.in`. For email, fill the `SMTP_*` lines. Options:

| Option | Notes |
|---|---|
| Brevo, Zoho Mail, Amazon SES | Free or cheap tiers (check current limits). Best deliverability if you add the SPF and DKIM records they give you in GoDaddy DNS. |
| Gmail with an **app password** | Quick for a pilot. Needs 2-step verification on. `SMTP_HOST=smtp.gmail.com`, `SMTP_USER` and `SMTP_FROM` = the Gmail address. |
| No email | Leave `SMTP_HOST` empty. Links are printed to the log and `manage.py` prints them: send them yourself. A good way to start. |

### Step 7. Start everything
```
docker compose -f compose.prod.yaml up -d --build
docker compose -f compose.prod.yaml ps
docker compose -f compose.prod.yaml logs -f caddy
```
The first build takes several minutes (it downloads the .NET SDK, Java and G++). In the Caddy log look for a line saying a certificate was obtained. Then open `https://quest.aalzar.in`: you should see the sign-in page.

### Step 8. Invite yourself, then Shubham
```
docker compose -f compose.prod.yaml exec web python3 manage.py invite you@example.com --name Dad --admin
docker compose -f compose.prod.yaml exec web python3 manage.py invite shubham@example.com --name Shubham --note "Built with love by your Father, just for you."
```
Open the printed link on your own phone first and sign in. Then send Shubham's link. The `--note` text appears on his welcome card; other learners see a generic line.

Everyday admin commands:

| Do this | Command (after `docker compose -f compose.prod.yaml exec web python3 manage.py`) |
|---|---|
| New sign-in link for someone | `link name@example.com` |
| See everyone and their weekly activity | `list` |
| Block someone (signs them out) | `disable name@example.com` |
| Allow again | `enable name@example.com` |
| Save a database copy | `backup` |

### Step 9. Run the acceptance tests (do not skip)
```
docker compose -f compose.prod.yaml exec web python3 smoke_test.py
```
Every line must say PASS: each language prints hello, an endless loop is stopped, endless printing is cut off, a 2 GB memory grab is refused, a 60 MB file is refused, learner code is not root, **no network**, the runner cannot be killed, and a fork bomb is contained. Then try by hand in the Playground:

1. Run an endless loop in each language. You get a "ran longer than" message and the site stays fast for others.
2. Run a C# lesson once (first C# run is the slowest).
3. Open the site on a phone, sign in with a link, finish a lesson, then open it on the laptop: the progress is there.
4. Watch the load while two people run Java at the same time: `docker stats` and `free -m`.

### Step 10. Backups and updates
Daily backup (cron as `deploy`: `crontab -e`):
```
17 2 * * * /opt/codequest/deploy/backup.sh >> /var/log/cq-backup.log 2>&1
```
Also copy `/opt/cq-backups` somewhere else now and then (your PC, or the provider's snapshot feature). **A backup you have not restored is a guess:** once, restore one copy on your PC and open it with `sqlite3`.

Update the app: upload the new zip (or `git pull`), then
```
cd /opt/codequest && docker compose -f compose.prod.yaml up -d --build && docker compose -f compose.prod.yaml exec web python3 smoke_test.py
```
Lessons are part of the image, so a content update is an update of the app. Learners' progress lives in the `cq_data` volume and survives rebuilds.

Check it is alive from outside: add a free uptime monitor (for example UptimeRobot) for `https://quest.aalzar.in/healthz`.

---

## 4. Security model, honestly

**What protects you**
- Invite-only; one-time links; tokens are stored only as hashes; the session cookie is HttpOnly, SameSite and Secure.
- Sign-in link requests are limited per address and per email; runs are limited per learner.
- Only Caddy is exposed. The runner has `network_mode: none`: it has no network card at all, so learners' code cannot reach the internet, your other containers or your database.
- Learners' programs run as a different Linux user from the runner, with CPU, memory, process, file-size and time limits, in a container that has all Linux capabilities removed except four the worker needs.
- Web container: read-only filesystem, no capabilities, 512 MB limit.

**What this does not give you**
- Containers share the server's kernel. A skilled attacker who finds a kernel bug could escape. That is why this is for **invited people you know**. Do not open sign-up to strangers on this design. The next step up (gVisor or a microVM runner) is possible later without changing the app.
- Two programs running at the same time share the same temporary space and could, in theory, peek at each other's files. They contain only lesson code.
- Memory limits for Java and .NET come from the container (2 GB), not from the program. A runaway Java program can use all of it until the container kills it; the runner restarts by itself.
- SQLite on one server: if the server dies you restore from backup. For a few learners that is fine.
- Emails that are not delivered: check spam, then use `manage.py link`.

---

## 5. If something goes wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Browser says certificate or connection error | DNS not pointing yet, or ports closed | `nslookup quest.aalzar.in`; `sudo ufw status` must allow 80 and 443; read `logs caddy`. Avoid restarting many times with wrong DNS (the certificate authority rate-limits). |
| Sign-in page says "check your email" but nothing comes | SMTP not set or wrong | `docker compose -f compose.prod.yaml logs web` shows the link (or the mail error). Use `manage.py link`. |
| "The code runner is not available" | runner is down or restarting | `docker compose -f compose.prod.yaml ps` and `logs runner`. |
| C# is very slow or fails | first run, low memory, or the offline restore needs a package | `docker compose ... exec runner dotnet --info`; check `free -m`; if it fails offline see "Known gaps". |
| "The runner is busy" often | all 2 slots in use | raise `CQ_RUNNER_SLOTS` and `RUNNER_MEM` in `.env` (only on a bigger VPS), then `up -d`. |
| Everything slow | RAM full (swap) | `docker stats`; upgrade the VPS to 4 GB or reduce slots. |

---

## 6. Known gaps (be honest with yourself)

- **Not tested by me:** the Docker images were not built, and the compose stack was not started, in the build environment (no Docker engine there). The Python code was tested directly, including sign-in, saving progress, the runner, limits and abuse cases. **Expect to fix small things on the first real deploy**, and read the logs.
- **C# offline in the runner:** the project is pre-built in the image, but `dotnet run` inside a container with no network is the part I am least sure about. `smoke_test.py` checks it. If it fails, tell me the error text.
- Some learners' lessons need Rust or Lua only in the Playground. Rust is off by default (`WITH_RUST=1` in `.env` to add it).
- No weekly summary email yet. `manage.py list` already shows weekly runs and active days; the email is a small next step.
- A "dress rehearsal" on your own PC is possible (`DOMAIN=localhost` in `.env`, then open `https://localhost` and accept the certificate warning). I have not tried it on Windows.

---

## 7. What I would do next
1. Deploy, run `smoke_test.py`, invite yourself only for two days.
2. Invite Shubham and watch `docker stats` during his sessions.
3. Weekly summary email (runs, active days, lessons finished).
4. Co-design session with Shubham: portal name, mascot, project themes.
5. Only then: more learners, and think about AI again.
