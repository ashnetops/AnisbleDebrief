# Talk script: From configlets to gMSAs

About 25–30 minutes, plus questions. It's written to be said out loud, to your friend ("you" = him). **Bold** lines are the one thing each slide should leave him with. *[Brackets]* are stage directions.

---

## Slide 1: From configlets to gMSAs (~1 min)

"I want to explain Ansible using something I've actually built, and then map it onto your gMSA project, so it isn't just theory.

Watch the three colours. Blue is my Arista world. Amber is your PI world. Teal is Ansible itself, which sits between the two. By the end you should see that the teal part is the same on both sides."

---

## Slide 2: Same engine, different targets (~2 min)

"If you remember one slide, make it this one.

Every Ansible job splits into three parts.

First, **data**. These are YAML files holding everything that's different from one machine to the next. For me that was VLANs and IP addresses. For you it'll be service names and account names.

Second, **logic**. That's the playbook and the Jinja2 templates. You write the steps once and they run the same way every time, on every machine.

Third, the **target**, which is where the change actually lands.

*[point to bottom cards]* In my case the target was CloudVision. Ansible built the configs and handed them to CVP, and CVP pushed them to the switches. In your case the target is Active Directory plus the Windows servers running PI. Ansible talks to them directly.

**The data and the target change. The engine in the middle doesn't.**"

---

## Slide 3: Ansible in five building blocks (~2 min)

"Five words cover about 90% of Ansible.

1. **Inventory** is the list of machines, in groups. My groups were leaf and spine switches. Yours would be PI servers by role: AF servers, Analysis servers, interface nodes.
2. **Variables** are what's different about each machine. They live in `group_vars` and `host_vars` files.
3. A **playbook** is an ordered list of tasks, like a runbook that executes itself.
4. **Modules** are the verbs. Each task calls one module. I used `cv_configlet_v3`. You'd use things like `win_service`.
5. **Templates** are Jinja2 files that turn variables into text. I generated switch configs with them. You can generate scripts, change records or reports.

*[point to bottom]* Two things make it safe for production. It's **agentless**, so nothing gets installed on your PI servers; it uses WinRM, which Windows already has. And it's **idempotent**: you describe the end state, and if a server is already right, Ansible leaves it alone. **Run it twice and the second run changes nothing.**"

---

## Slide 4: What happens when you run a playbook (~1.5 min)

"The control node is wherever Ansible runs: a laptop, a jump host, or AWX if your team has it.

It connects out to targets in different ways. Network controllers like CVP over an HTTPS API, Linux over SSH, and **Windows over WinRM with Kerberos**, which is the one that matters for you.

Then for every task it does the same four things. Connect. Compare the current state with the desired state. Change only if they're different. At the end you get a recap per host: ok, changed or failed.

The flag to remember is **`--check --diff`**. That's a dry run. It shows you exactly what *would* change without touching anything. That's what you attach to a change request."

---

## Slide 5: My workflow: YAML + Jinja2 to configlets to CVP (~2 min)

"Here's what I actually built. *[walk left to right]*

One: a YAML file per switch with hostname, VLANs, IPs and BGP. Two: Jinja2 templates holding the structure of an EOS config. Three: Ansible combines the two into a complete configlet per switch. Four: Ansible uploads it to CloudVision and assigns it to the right device. Five: CVP pushes it to the switch.

*[point to the bottom box]* **This is the most important point for your project.** Ansible never logged into a switch. CVP did the last mile, and it gave me approvals, change control and rollback for free.

You don't have a CVP. In your project, Ansible does the whole job, so **approvals, validation and rollback have to be designed into the playbooks.** We'll come back to that."

---

## Slide 6: Anatomy: data + template = config (~1.5 min)

"Here's the actual mechanics.

On the left is the data for one switch, leaf1: its hostname, management IP and two VLANs. In the middle is the template. Anything in double curly braces is filled in from the YAML. The `for` loop repeats the VLAN block for each VLAN in the list. On the right is the result, a finished config.

If I add a third VLAN, I edit one line of YAML and the template handles it. For a hundred switches it's still one template and a hundred small YAML files.

Then three modules push it: upload the configlet, assign it to the device, run the task.

**Keep this picture in your head: data plus template equals output.** In a few slides you'll see the exact same thing producing PowerShell instead of switch config."

---

## Slide 7: The PI System in one picture (~2 min)

"Now your side. Correct me if your setup differs.

Data comes from plant systems: PLCs, DCS, OPC servers. Interfaces and connectors collect it, buffer it and send it to the **PI Data Archive**, the time-series store. **PI AF** holds the asset model and sits on SQL Server. Analysis, Notifications, Web API and Vision consume the data. **PI SMT** is your admin console.

*[point to the dark panel]* Here's why this matters for gMSA. Most of these boxes are **Windows services**, and every service logs on as some identity. Some run as Local System or a virtual account. The ones on **domain service accounts** are your migration candidates.

That account has also been *granted* things over the years: PI mappings, AF identities, SQL logins, folder rights. **When you change the identity, every one of those grants has to follow it.** That's where most of the risk is."

*[Ask him: "Which services in your environment run under domain accounts today?"]*

---

## Slide 8: Traditional service account vs gMSA (~1.5 min)

"Why do the project at all?

On the left: a traditional service account. Someone set the password, probably years ago, probably set to never expire. It's written down somewhere. Rotating it means updating every server by hand, often with an outage. It can usually log on interactively, so attackers like it.

On the right: a **group managed service account**. Active Directory generates a long random password and **rotates it automatically**, every 30 days by default. Nobody knows it, so nobody can leak it. **Only computers you approve can retrieve it.** You can spot one because the name ends in a dollar sign.

The prerequisites are at the bottom: a KDS root key in the forest, Server 2012 or later, and a PI component version that supports gMSA. Check that last one with AVEVA's documentation for each component."

---

## Slide 9: The migration workflow, step by step (~2.5 min)

"This is the whole job, done by hand. *[walk through]*

1. **Discover.** Find every PI service, the account it runs as, and *everywhere* that account is used.
2. **Prepare AD.** Create the KDS root key once per forest, plus an AD group containing the PI server computer accounts.
3. **Create the gMSA** and say that group is allowed to retrieve its password.
4. **Install it on the host** and run `Test-ADServiceAccount`. If it returns True, the server can fetch the password.
5. **Grant access.** Log on as a service, folder permissions, SQL login for AF, PI mappings, AF identities. **This is the step that causes outages if something is missed.**
6. **Switch the logon** to `DOMAIN\gmsa_name$` with a blank password, and restart.
7. **Validate.** Is the service running? Is data flowing? Any auth errors in the message log?
8. **Decommission.** Disable the old account. Don't delete it until the soak period is over, because it's your rollback.

*[pause]* Now picture doing that across dozens of servers, consistently, at 2am in a change window. That's the argument for Ansible."

---

## Slide 10: Inside PI SMT: permissions that follow the account (~1.5 min)

"Where does SMT fit in? Two places, highlighted on the left.

**Mappings & Trusts.** A mapping links a Windows account to a PI Identity, and the identity carries the actual permissions. If you switch a service to a gMSA with no mapping, it can start fine but have no rights, which is a confusing failure. **Add the mapping before cutover.** If your standards allow it, map an AD group that contains the gMSA instead of the account itself.

**AF security** is the same idea on the AF Server, managed in PI System Explorer. Give it a SQL login too if the service touches the AF database.

**Message logs** are your first stop after cutover. Look for authentication or access-denied errors from the migrated service.

Good news for automation: PI mappings can be scripted with the PowerShell Tools for the PI System, which means Ansible can do them."

---

## Slide 11: Same pattern, different targets (~2 min)

"This table is the whole comparison. *[go row by row, quickly]*

- **Inventory:** my switches by pod, your PI servers by role.
- **Variables:** my VLANs and IPs, your service names, old account, gMSA name and PI identity.
- **Template output:** my EOS configlet, your PowerShell script, runbook or change record.
- **Connection:** my CVP API, your WinRM.
- **Approval gate:** my CVP change control, your change request with the `--check` output attached.
- **Apply:** my CVP task, your `win_service` switching the logon.
- **Validate:** my compliance checks, your service state and logs.
- **Rollback:** my CVP snapshot, your service pointed back at the old, disabled account.

**Every row has an equivalent. Only the right-hand column is new for you.**"

---

## Slide 12: Where Ansible fits in his workflow (~2 min)

"Don't automate everything on day one. Here's how I'd split it.

**Teal means automate freely.** **Discovery** is the perfect first playbook. It's read-only and zero-risk, and it builds the inventory and variable files everything else needs. Installing and testing the gMSA, granting access and validating are all repetitive and easy to get wrong, which is ideal for automation.

**Amber means automate, but with approval.** Creating the gMSA and switching the logon are the steps that change things. Automate them, but gate them behind a change request and run **one server at a time**.

**Grey stays human.** The KDS root key is a one-time AD decision. Decommissioning the old account is a sign-off after the soak period, and only then does a playbook disable it.

*[Ask him: "Does your team have AWX or Ansible Automation Platform, or would this run from a jump host?"]*"

---

## Slide 13: Example: inventory and variables (~1.5 min)

"Here's what it looks like on disk.

On the left is the inventory. PI servers are grouped by role, just like my switch groups. The `vars` at the top say: connect over WinRM on port 5986 using Kerberos. That's the standard way to reach domain-joined Windows servers.

On the right is one server's variables. The AF service, its old account, the new gMSA name, the PI identity it should map to, and a folder it needs access to.

*[point to bottom box]* Same idea as my `leaf1.yml`. **The playbook never hard-codes a server or account name. Adding a server means adding a YAML file.** And your discovery playbook can help generate these files."

---

## Slide 14: Example: the migration playbook (~2 min)

"This is a simplified playbook. *[walk through with the callouts on the right]*

**`serial: 1`** means one server at a time. If one fails, it stops before touching the next.

The first task installs and tests the gMSA. Notice **`become_user: SYSTEM`**. That runs the command as the computer's own account, which is the identity allowed to fetch the password. It also avoids the Kerberos 'double hop' problem, which catches almost everyone running AD commands over WinRM.

In the middle is where the grant-access tasks go: Log on as a service, folder permissions and PI mappings. They're the same style, one module per task.

The last task is the actual cutover. `win_service` with the gMSA name ending in a dollar sign, no password, restart.

A real version would add pre-checks, a validation task, and a **rescue block** that switches back to the old account if validation fails. Notice it has the same shape as my CVP playbook: loop over variables, one module per task."

---

## Slide 15: Jinja2 still has a job (~1.5 min)

"This is where my Arista skills carry over directly.

On the left is a Jinja2 template, but instead of switch config it produces **PowerShell**. It connects to the Data Archive and adds a PI mapping for every gMSA in that server's variables. On the right is the rendered script for one server.

It's exactly the same trick as slide 6: data plus template equals output.

*[point to bottom cards]* Three uses. **Scripts** the PI team can review before they run, which is a good way to build trust in automation. **Change records**, so each server's CR lists exactly what changes. And **reports**, with before-and-after tables of services and accounts for sign-off."

---

## Slide 16: Rolling it out safely (~1.5 min)

"Remember that we don't have CVP's safety net, so we build our own.

*[top row]* Roll out in waves: lab, dev, test, then a small production wave, then the rest. Smallest blast radius first.

Four habits:

1. **Dry run first.** Attach the `--check --diff` output to the change request. That's your CVP change-control preview.
2. **Pre- and post-checks.** Record service state and data flow before the change, assert the same after, and fail fast.
3. **Built-in rollback.** The old account stays disabled, not deleted, and the playbook knows how to switch back.
4. **Secrets in Vault.** Any old password you need for rollback goes in Ansible Vault, never in plain YAML."

---

## Slide 17: Gotchas to plan for (~2 min)

"These are the things that make a first attempt look broken when it isn't.

- **KDS root key delay.** After creating it, AD needs about 10 hours to replicate before gMSAs work. Don't plan the key and the first gMSA in the same change window.
- **Group membership refresh.** When you add a server to the allowed group, it needs a new Kerberos ticket before it can fetch the password, so reboot it or purge its tickets.
- **Kerberos double hop.** AD commands over WinRM fail without delegation. Run them as SYSTEM or from an AD management server.
- **Vendor support.** Confirm with AVEVA's documentation that each PI component and version supports gMSA.
- **Hidden dependencies.** The old account might also run a scheduled task, a SQL job or own a file share. That's why discovery comes first.
- **Restart impact.** Restarting briefly interrupts data. Rely on interface buffering, use change windows, and do one member of any collective or cluster at a time."

---

## Slide 18: Suggested next steps (~1.5 min)

"So, how to start without risking anything:

1. **Build a lab**: one domain controller, one PI server, one Ansible control node.
2. **Write the discovery playbook.** It's read-only, safe, and immediately useful. Even if you never automate the rest, you get an accurate inventory of every service and account.
3. **Template the paperwork.** Use Jinja2 for change records and PI mapping scripts. That's exactly what I did with configlets.
4. **Pilot one non-production service** end to end, and *test the rollback*, before anything goes near production.

Happy to sit with you and build the discovery playbook together. That's the best first step."

*[Open for questions.]*

---

### If he asks…

- **"Why not just a PowerShell script?"** You could. Ansible adds an inventory, per-host variables, dry runs, one-at-a-time rollouts, a clear ok/changed/failed report, and the same tool working across Windows, Linux and network devices. It also keeps everything in Git.
- **"Do we need to install anything on the PI servers?"** No. WinRM is built into Windows; it may just need enabling over HTTPS.
- **"What if a service doesn't support gMSA?"** Leave it on a traditional account, but still use Ansible for discovery and documentation. Flag it in the report.
- **"Is this production-ready code?"** No. The slides are simplified to teach the pattern. Real playbooks need pre-checks, validation, rescue/rollback and testing in a lab first.
