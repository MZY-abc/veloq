<div align="center">

# ◒ &nbsp; veloq

### What would you gain by adding one more plugin?

A discovery skill for Codex that starts with what you can already do.

[Try it](#try-it) &nbsp; · &nbsp; [See a decision](#the-hidden-waterfall) &nbsp; · &nbsp; [Install](#install) &nbsp; · &nbsp; [Read the rules](skills/veloq/SKILL.md)

</div>

---

## Try it

Give veloq a task in your own language. Include any constraints that would rule out a candidate.

```text
$veloq Speed up the first load of my Next.js dashboard without changing the API.
```

Codex sketches its likely approach, looks for plugins and skills that improve a specific step, and pauses. You can choose a candidate, combine compatible options, or keep the default. **An empty shortlist is a valid result.**

## The hidden waterfall

Imagine Codex starts by profiling the dashboard's charts. Meanwhile, the server waits for the profile before it even asks for recent orders.

```ts
const profile = await getProfile(userId)
const orders = await getRecentOrders(userId)
```

> **The decision** · Does the second request actually need the first result?

| Stage | Gap | Candidate | Type | What changes |
| --- | --- | --- | --- | --- |
| Server data fetching | A rendering profile can miss sequential requests | **A** · [Vercel React Best Practices](https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/rules/async-parallel.md) | Standalone skill (Unverified) | Extends the review to request dependencies and identifies independent reads that can run in parallel. |

**What would change?** If both reads are independently authorized, they can start together with `Promise.all`. If the profile determines access to orders, keep that check first. If Codex already plans to trace request dependencies, A drops off the shortlist.

**Your move** · “Use A” or “Keep the default.”

<sub>Illustrative report. A live report also lists the sources actually checked. Installation status depends on your environment.</sub>

## Where veloq looks

| Search surface | Question |
| --- | --- |
| Current session | Is something you already have going unused? |
| Official plugin directory | Which integration exposes the exact operation? |
| Official skill catalog | Does a maintained skill cover the gap? |
| GitHub & skills.sh | Can the original instructions or source support the claim? |
| Specialist marketplaces, when relevant | Does the plugin run in your host application, and can Codex reach it? |

Each report distinguishes **checked**, **partial**, **unavailable** and **skipped** sources. A missing directory limits coverage. An installed connector may still need an account connection.

## Install

With Git access to this repository, clone it and copy just the skill into your personal skills directory. If you already have a folder named `veloq` there, compare the versions before replacing it.

**macOS / Linux**

```sh
git clone https://github.com/MZY-abc/veloq.git
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/veloq && cp -R veloq/skills/veloq ~/.agents/skills/veloq
```

**Windows · PowerShell**

```powershell
git clone https://github.com/MZY-abc/veloq.git
$target = Join-Path $HOME '.agents/skills/veloq'
if (Test-Path $target) { throw 'An existing veloq installation was found.' }
New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
Copy-Item -Recurse -LiteralPath ./veloq/skills/veloq -Destination $target
```

For one project, copy [skills/veloq](skills/veloq) into its `.agents/skills/` directory instead. Open a fresh Codex session and try the prompt above. If the skill is missing, restart Codex and check that the installed path ends in `skills/veloq/SKILL.md`.

## What happens when you call it?

| | Explicit · `$veloq` | Automatic · ordinary work |
| --- | --- | --- |
| Search | Attempts all five core sources within your constraints | Investigates a concrete gap when useful |
| Output | Baseline, up to three picks by default, coverage and tradeoffs | A short suggestion when worthwhile |
| Execution | Waits for your choice, even with zero picks | Continues within the task's existing permissions |

The skill is written in Markdown. It uses the host's available search and catalog tools. It keeps no preference database or recommendation history. Explicit discovery uses public search terms and leaves private task files untouched. Choosing an option grants no extra permissions.

<div align="center">

**◒** &nbsp; [Inspect the skill](skills/veloq/SKILL.md) &nbsp; · &nbsp; [Codex configuration](skills/veloq/agents/openai.yaml)

</div>
