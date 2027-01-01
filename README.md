<div align="center">

# ◒ &nbsp; veloq

### What would you gain by adding one more plugin?

A discovery skill for Codex that starts with what you can already do.

[Try it](#try-it) &nbsp; · &nbsp; [See a decision](#from-swatch-to-shirt) &nbsp; · &nbsp; [Install](#install) &nbsp; · &nbsp; [Read the rules](skills/veloq/SKILL.md)

</div>

---

## Try it

Give veloq a task in your own language. Include any constraints that would rule out a candidate.

```text
$veloq Turn a fabric photo into a rotatable 3D shirt. Keep the photo on my machine.
```

Codex sketches its likely approach, looks for plugins and skills that improve a specific step, and pauses. You can choose a candidate, combine compatible options, or keep the default. **An empty shortlist is a valid result.**

## From swatch to shirt

Imagine you already have a shirt mesh. Codex can map your photograph onto it. Then you notice the pinstripes bend around the shoulders.

> **The decision** · Would an extra skill help the pattern follow the fabric?

| Stage | Gap | Candidate | Type | What changes |
| --- | --- | --- | --- | --- |
| Texture fitting | Stripes stretch across the sleeves | **A** · [blender-uv-texturing](https://skills.sh/roble3/cc-blender-skill/blender-uv-texturing) | Standalone skill (Unverified) | Adds guidance for inspecting UV islands and adjusting texture fit before export. |

**Tradeoff** · This example assumes the default approach skips a UV inspection. If that check is already covered, A drops out. The skill needs a compatible Blender setup. Local data handling and the connection to Blender still need verification.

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
