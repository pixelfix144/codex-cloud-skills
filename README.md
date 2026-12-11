# Codex Cloud skills bundle

This repository puts the locally installed skills in the Codex project scope:

```text
.agents/skills/<skill-name>/SKILL.md
```

The bundle contains 61 valid skills gathered from `~/.agents/skills` and
`~/.codex/skills`. When a skill existed in both locations, the `~/.agents`
copy was retained. The bundled `.system` directory and the `learned` folder
(which has no `SKILL.md`) were excluded.

Connect this repository to Codex Cloud, or copy it into a project repository.
