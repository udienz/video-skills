# video-skills

Production skills for [video-engines](https://github.com/udienz/video-engines). Each folder under
`skills/` is one skill: a `SKILL.md` with its supporting files (references, scripts, examples).

video-engines reads this repository on a schedule and installs every valid skill, so a change here
reaches the runner without a video-engines deploy. A skill that fails validation is skipped and the
previous version keeps running.

## Layout

```
skills/<name>/SKILL.md      required; frontmatter has name (same as the folder) and description
skills/<name>/...           optional supporting files
```

Add `studio_contract: 1` to the frontmatter of a skill written for the current Studio contract.
