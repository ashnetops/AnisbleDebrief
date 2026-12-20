# Debrief lab: Ansible from configlets to gMSAs

A hands-on lab for after the talk, about **60–75 minutes**. You do it together, ideally with him typing.

**No Active Directory, PI or Windows servers are needed.** The "servers", AD and PI Data Archive are simulated with plain text files under `sim/`, so you can safely break things. Every simulated task is named after the real module it stands in for (for example `real: win_service`). `windows/` has the real-module versions for later.

| What's simulated | Where it lives | Real-world equivalent |
|---|---|---|
| A Windows service and its logon account | `sim/servers/<host>/services/<svc>.logon` | Services console, `win_service` |
| User rights on a server | `sim/servers/<host>/user_rights.txt` | Local Security Policy, `win_user_right` |
| gMSAs and which computers can use them | `sim/ad/gmsa.yml` | AD, `PrincipalsAllowedToRetrieveManagedPassword` |
| PI mappings | `sim/pi_da/mappings.txt` | PI SMT > Security > Mappings & Trusts |

---

## Setup (do this before the session, ~10 min)

Ansible runs on Linux, so on Windows use **WSL (Ubuntu)**.

```bash
# 1. Install Ansible in a virtual environment (once)
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible-core

# 2. Copy the lab INTO the Linux home folder.
#    Ansible ignores ansible.cfg in world-writable folders such as /mnt/c/...
cp -r /mnt/c/Users/<you>/Documents/LearningBoard/ansible-gmsa-lab ~/
cd ~/ansible-gmsa-lab

# 3. Build the simulated environment
ansible-playbook 00_reset_lab.yml
```

You can rerun `00_reset_lab.yml` at any time to start fresh.

## Lab map

```
ansible.cfg                  points at the inventory
inventory/lab.yml            WHICH machines (switches + PI servers, in groups)
inventory/group_vars/all.yml shared variables (domain, PI Data Archive name)
inventory/host_vars/*.yml    WHAT differs per machine
templates/*.j2               Jinja2: configlets, scripts, reports
00_reset_lab.yml             builds sim/ (the "real world")
01_arista_configlets.yml     warm-up: your world
02_discover.yml              migration step 1: read-only discovery
03_generate_artifacts.yml    Jinja2: PI mapping scripts + change records
04_migrate.yml               migration steps 4-7 (+ tasks/migrate_one.yml)
05_rollback.yml              planned rollback
windows/                     OPTIONAL real-Windows versions
```

---

## Exercise 1: Warm-up in the Arista world (10 min)

**Slides 5–6.** Start where you're the expert.

```bash
ansible-playbook 01_arista_configlets.yml
cat output/configlets/leaf1.cfg
```

1. Open `inventory/host_vars/leaf1.yml` and `templates/leaf.j2` side by side with the output. **Data + template = config.**
2. Add a VLAN to `leaf1.yml`, for example `- { id: 40, name: MGMT }`, and run the playbook again.
3. **Look at the recap:** leaf1 shows `changed=1` and leaf2 shows `changed=0`. Only what changed was touched. That's idempotence.

> Ask him: "If we had 200 switches, what would change in this playbook?" (Answer: nothing. Only the inventory and host_vars.)

## Exercise 2: Read the inventory and variables (5 min)

**Slides 3 and 13.**

```bash
ansible-inventory --graph
ansible-inventory --host PI-HIST-01
```

- See that PI servers are grouped by role, the same way switches were grouped.
- `--host PI-HIST-01` shows the variables Ansible will use for that server: the merged group_vars and host_vars.

## Exercise 3: Discovery (10 min)

**Migration step 1. Slide 12: "Discovery is the perfect first playbook."**

```bash
ansible-playbook 02_discover.yml
cat output/discovery_report.md
```

Look for two findings Ansible surfaced:
1. `AFService` runs on a domain account but is **not in the migration plan** (marked **NO**).
2. `LAB\svc_af` is **shared** by two services. If you migrate only one service and later disable the old account, the other service breaks.

> This is the "hidden dependencies" gotcha from slide 17, found automatically before anything was changed.

**Discuss:** should `AFService` get its own gMSA, share `gmsa_af01`, or stay on a traditional account? Leave host_vars as they are for now.

## Exercise 4: Jinja2 for the paperwork (5 min)

**Slide 15.**

```bash
ansible-playbook 03_generate_artifacts.yml
cat output/PI-HIST-01/pi_mapping.ps1
cat output/PI-AF-01/change_record.md
```

The same template engine that made configlets now writes a **PowerShell script for review** and a **change record**, one per server, from the same host_vars.

## Exercise 5: Dry run, then the real thing (10 min)

**Slides 14 and 16.**

```bash
ansible-playbook 04_migrate.yml --check --diff --limit PI-HIST-01
cat sim/servers/PI-HIST-01/services/piarchss.logon     # still LAB\svc_pi
```

`--check --diff` shows exactly what *would* change (the logon right, the PI mapping and the logon account) without changing anything. **This is what you attach to the change request.**

Now run it for real on all PI servers:

```bash
ansible-playbook 04_migrate.yml
```

**What you should see:**
- `PI-HIST-01` migrates successfully.
- `PI-BUF-01` **fails** at the Test-ADServiceAccount step: *"the computer is not allowed to retrieve the password"*. The AD team never added it to the gMSA's allowed group.
- The rescue block runs, and **the play stops**. `PI-AF-01` is never touched. That's `serial: 1` doing its job.

```bash
for f in sim/servers/*/services/*.logon; do echo "$f: $(cat $f)"; done
```

## Exercise 6: Fix the root cause and rerun (5 min)

Play the AD team: edit `sim/ad/gmsa.yml` and add `PI-BUF-01` to `gmsa_buf01`:

```yaml
gmsa_buf01:
    allowed_hosts:
    - PI-BUF-01
```

```bash
ansible-playbook 04_migrate.yml      # PI-HIST-01: changed=0, others migrate
ansible-playbook 04_migrate.yml      # run AGAIN: changed=0 everywhere
```

**Point to make:** the second run changes nothing. That's why it's safe to just rerun after fixing a problem, with no special "resume" logic needed.

```bash
cat sim/pi_da/mappings.txt
```

> In real life: after adding a computer to the group, it needs a fresh Kerberos ticket (reboot or `klist purge`). See slide 17.

## Exercise 7: Break it on purpose, see the automatic rollback (10 min)

**Slide 16: "Built-in rollback."** Simulate someone forgetting the PI mapping.

```bash
ansible-playbook 00_reset_lab.yml            # start fresh
```

In `tasks/migrate_one.yml`, find the task `add PI mapping on ...` and disable it by adding `when: false` at the same indent as `ansible.builtin.lineinfile:`:

```yaml
    - name: "{{ m.service }} | add PI mapping on {{ pi_da }} (real: Add-PIMapping)"
      when: false          # <- add this line
      ansible.builtin.lineinfile:
```

```bash
ansible-playbook 04_migrate.yml --limit PI-HIST-01
cat sim/servers/PI-HIST-01/services/piarchss.logon
```

**What you should see:** the logon switches to the gMSA, **validation fails** ("would start with no rights"), the **rescue block switches it back** to `LAB\svc_pi`, and the run stops.

In real life this is the service that "starts fine but can't read or write any PI data". Here it was caught and reverted in seconds.

**Remove the `when: false` line** when you're done.

## Exercise 8: Planned rollback (5 min)

```bash
ansible-playbook 00_reset_lab.yml
sed -i 's/allowed_hosts: \[\]/allowed_hosts: [PI-BUF-01]/' sim/ad/gmsa.yml
ansible-playbook 04_migrate.yml
ansible-playbook 05_rollback.yml --limit PI-AF-01
for f in sim/servers/*/services/*.logon; do echo "$f: $(cat $f)"; done
```

`--limit` targets one server. Rolling back is a normal, tested operation, not an emergency. That's why the old accounts stay **disabled, not deleted** until the soak period ends.

---

## Stretch goals (if there's time)

1. **Close the discovery gap.** Add `AFService` to `inventory/host_vars/PI-AF-01.yml` (decide on the gMSA name), then add it to `sim/ad/gmsa.yml`. Rerun 02, 03 and 04 and watch the report change.
2. **Add a server.** Add `PI-INT-01` (an Interface server) to the inventory with a host_vars file and seed it in `00_reset_lab.yml`. Note how no playbook changes.
3. **Add a task.** Grant folder access by writing `FolderAccess <path> <gmsa>` to a `folder_acls.txt` file (real: `ansible.windows.win_acl`), and check for it in the validate step.

## Debrief questions

1. Which parts of this were identical to the Arista workflow? Which were different?
2. In your real environment, what's the equivalent of `sim/ad/gmsa.yml`? Who owns it?
3. What would discovery find in *your* PI estate that you don't know about today?
4. Which steps would your change board want to approve separately?
5. What's the smallest real thing you could automate next week? (Hint: the read-only `windows/discover.yml` on a test server.)

## What comes next: from this lab to the real project

The lab teaches the core ideas. The real project has **12 phases**. The table shows what this lab already covers and where each remaining piece gets built. He writes the code in the follow-up mini-projects; you review it.

| # | Phase | In this lab | Built next in |
|---|---|---|---|
| 1 | Discovery | ✅ Exercise 3 (report) | Mini-project 1: real servers, **CSV** output |
| 2 | Inventory | Partly: YAML inventory by role | Mini-project 1: CSV/JSON inventory, **site** groups |
| 3 | Mapping | ✅ host_vars per server | Mini-project 3: read a **mapping CSV** instead |
| 4 | Prerequisites | ✅ Test-ADServiceAccount (simulated) | Mini-project 3: real `win_powershell` check |
| 5 | Authentication | ❌ | Mini-project 3: **SPN** and Kerberos checks |
| 6 | Backup | ❌ (rollback uses host_vars) | Mini-project 3: save current account + startup type to JSON first |
| 7 | Migration | ✅ Exercise 5 | Mini-project 3: real `win_service` |
| 8 | Restart order | ❌ | Mini-project 2: **handlers**, restart in dependency order |
| 9 | Validation | ✅ Simulated | Mini-project 3: service state, PI message log, data flow |
| 10 | Rollback | ✅ Exercises 7–8 | Mini-project 3: roll back from the backup file |
| 11 | Reporting | ❌ | Mini-project 3: `always` block, success / failed / skipped report |
| 12 | Deployment | Partly: `serial`, `--limit` | Mini-project 3: DEV → Acceptance → Prod, site by site |

### Mini-project 1: Windows service discovery (read-only)

- **Goal:** collect every service, its state, startup type and logon account from real test servers into one CSV.
- **Learn:** WinRM setup, `ansible.windows.win_ping`, `win_service_info`, `register`, loops, filters, writing CSV with a Jinja2 template, inventory groups by **site and role**.
- **Start from:** `windows/discover.yml`.
- **Done when:** one command produces `discovery.csv` for all lab servers, and rerunning it gives the same file.

### Mini-project 2: Windows service management

- **Goal:** start, stop and restart dummy services in a defined order, and confirm each is running.
- **Learn:** `win_service` states, `when` conditions, **handlers** (`notify`, `listen`, `meta: flush_handlers`), restart order as a variable (for example, buffer before interface), waiting for a service to reach `started`, **roles** (`ansible-galaxy role init`).
- **Done when:** a role restarts a group of dummy services in order and fails clearly if one doesn't come back.

### Mini-project 3: automated gMSA migration (lab domain)

- **Goal:** the full flow, from a **server list + mapping CSV** in to a **consolidated report** out.
- **Learn:** reading CSV (`community.general.read_csv`), roles per phase (discover, precheck, backup, migrate, validate, report), **SPN checks** (`Get-ADServiceAccount -Properties ServicePrincipalNames` or `setspn -L` through `win_powershell`), backup to JSON on the control node, `block` / `rescue` / **`always`**, Ansible Vault, `serial` with site-by-site groups, Git, and optionally AWX.
- **Done when:** one run migrates the approved services in the lab domain, rolls back a deliberately broken one from its backup, and writes a report listing every service as success, failed or skipped.

> **Check with the PI team:** PI Data Archive (Historian) subsystems such as `piarchss` normally run as built-in accounts. Confirm with AVEVA documentation which PI services are really in scope before planning the production migration.

## Moving to real Windows (later)

Mini-project 1 starts here. `windows/` contains the same playbooks with real modules (`win_service_info`, `win_powershell`, `win_user_right`, `win_service`). They pass `--syntax-check` but **have not been run against a live domain**. Start with `discover.yml` (read-only) on a **test** server, and always run `--check` first. Setup notes are at the top of `windows/inventory.example.yml`.

## Cheat sheet

| Command | What it does |
|---|---|
| `ansible-playbook X.yml` | Run a playbook |
| `--check --diff` | Dry run: show what would change |
| `--limit PI-HIST-01` | Only this host (or group) |
| `-v`, `-vvv` | More detail |
| `ansible-inventory --graph` | Show groups and hosts |
| `ansible-inventory --host H` | Show variables for a host |
| `--syntax-check` | Validate YAML without running |
