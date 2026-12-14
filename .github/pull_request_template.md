## Summary

<!-- What does this PR change, and why? -->

## Plugin version

Claude Code only delivers a plugin update when its `version` changes. If this PR changes anything under `plugins/justworks/` without a version bump, Claude Code users won't receive it, even if they run `claude plugin update`.

- [ ] This PR doesn't change anything under `plugins/justworks/`, **or**
- [ ] I bumped `version` to the same new value in all three manifests:
  - `plugins/justworks/.claude-plugin/plugin.json`
  - `plugins/justworks/.codex-plugin/plugin.json`
  - `plugins/justworks/.cursor-plugin/plugin.json`

**Which number to bump**

- **Patch** (0.1.0 → 0.1.1): wording fixes or small behavior tweaks within a skill.
- **Minor** (0.1.x → 0.2.0): a new skill, or a noticeable new capability.
- **Major** (→ 1.0.0): removing or renaming a skill, or anything else that changes how people already use the plugin.

Keep the three versions identical so a version number means the same thing in every client.

## Skill zips

The Justworks website links to a downloadable zip of each skill at a fixed URL:

`https://github.com/justworkshr/mcp-marketplace/raw/main/downloads/skills/<skill-name>.zip`

If this PR adds, updates, renames, or removes anything under `plugins/justworks/skills/`, update the zips in the same PR so the downloads match what's on `main`.

- [ ] This PR doesn't change any skills, **or**
- [ ] Every skill added or updated in this PR has its zip rebuilt at `downloads/skills/<skill-name>.zip`
- [ ] No zip was renamed or deleted while the website still links to it

**Rules**

- **Name each zip after its skill folder.** `plugins/justworks/skills/time-off/` → `downloads/skills/time-off.zip`. The file name is part of the download URL.
- **Never rename or delete a zip the website links to.** If you rename a skill, keep publishing a zip under the old name too, until the website link is updated. If you remove a skill, remove its link from the website first.
- **Rebuild the zip from the skill folder; don't edit it by hand.** From the repo root:

  ```sh
  rm -f downloads/skills/<skill-name>.zip
  (cd plugins/justworks/skills && zip -rX ../../../downloads/skills/<skill-name>.zip <skill-name> -x '*.DS_Store')
  ```

  Deleting the old zip first stops files removed from the skill from lingering in the archive. The zip should contain the skill folder at its top level, with `SKILL.md` inside it.
