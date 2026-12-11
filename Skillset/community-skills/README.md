# Community skills

Two popular upstream skills, vendored here as snapshots alongside the existing custom spec → build → review skills. The `grilling` folder is a required companion to `grill-me`, not a third independent selection.

| Skill | Use | Source and snapshot | License |
| --- | --- | --- | --- |
| `grill-me` + `grilling` | Interview and stress-test a plan before implementation. Invoke `/grill-me`; it delegates to `grilling`. | [mattpocock/skills](https://github.com/mattpocock/skills/tree/5bcbabacf49c8158152a05ce361e0b5b846dd888/skills/productivity) at `5bcbabacf49c8158152a05ce361e0b5b846dd888` | MIT; upstream license included in both folders |
| `vercel-react-best-practices` | Review or write React and Next.js code with performance guidance and detailed rule references. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/react-best-practices) at `18e8440f8e9eebe072fe1617bf19af957e942a97` | MIT, as stated in the skill and upstream README; upstream provides no separate license file |

## Why these?

The [skills.sh leaderboard](https://www.skills.sh/) and [Linkly's December 11, 2026 ranking](https://linkly.ai/skills) list both among widely installed skills: approximately 1.7 million installs for `grill-me` and 979,000 for `vercel-react-best-practices`. These are reported installs across supported agents, not counts of Claude users, requests, or quality. They change over time. The existing collection already contains frontend-design, brainstorming and systematic-debugging in `The Best Claude Skill Sets.zip`; these selections add different workflows.

## Install for Claude Code

From the root of the project where you want the skills available, copy the folders from this checkout into `.claude/skills/` (replace `/path/to/Claude-skill-sets` with the actual checkout path):

```sh
mkdir -p .claude/skills
cp -R /path/to/Claude-skill-sets/Skillset/community-skills/grill-me .claude/skills/
cp -R /path/to/Claude-skill-sets/Skillset/community-skills/grilling .claude/skills/
cp -R /path/to/Claude-skill-sets/Skillset/community-skills/vercel-react-best-practices .claude/skills/
```

Install both `grill-me` and `grilling` together. Use fresh destination folders to avoid mixing snapshots with older files. Invoke `/grill-me` to interview a plan; the React skill can be invoked as `/vercel-react-best-practices` or selected automatically for relevant work. To make them available across projects, use `~/.claude/skills/` instead. These copies do not auto-update; compare with the upstream commits before updating. Read any third-party skill and its supporting files before enabling it, since instructions can influence tool use.
