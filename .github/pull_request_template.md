## Summary

<!-- What does this PR change, and why? -->

## Checklist

- [ ] If anything under `plugins/justworks/` changed, `version` is bumped to the same value in all three plugin manifests (Claude Code, Codex, Grok Build)
- [ ] If any skill was added or updated, its zip in `downloads/skills/` is rebuilt
- [ ] No zip the website links to was renamed or deleted

**Rules for plugin versioning**

Why is plugin versioning important? If updates to a plugin are not reflected by a change to the version, some clients will not pull in the changes.

- **Patch** (0.1.0 → 0.1.1): wording fixes or small behavior tweaks within a skill.
- **Minor** (0.1.x → 0.2.0): a new skill, or a noticeable new capability.
- **Major** (→ 1.0.0): removing or renaming a skill, or anything else that changes how people already use the plugin.
