# Look Development Artist for Claude Code

Use after modeling and before lighting lock to author and verify materials, textures and surface detail in the target shots.

## Install

1. Review the [agent definition](.claude/agents/look-development-artist.md) and download the [raw Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-look-development-artist/main/.claude/agents/look-development-artist.md).
2. Save it as `.claude/agents/look-development-artist.md` in the project you want to use. For user-wide availability, choose `~/.claude/agents/look-development-artist.md` instead. Preserve the filename and YAML header. Compare an existing same-name definition before replacing it.
3. Open Claude Code in the project and check `/agents` for `look-development-artist`. If a manually added definition is missing, restart the session and check its location. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

## Try it

> Use look-development-artist on this assignment. Make the woven cloth, embroidery and metal zipper on the supplied jacket read distinctly. Compare the materials in neutral and story lighting at our delivery size.

Supply the approved brief, versioned source files, shot IDs or frame ranges, and the available references. Specify review only or authorize a scoped, reversible change. Verify the resulting delegation in Claude Code and inspect the returned artifact or evidence.

## What to verify

Return the material versions, texture sources, UV dependencies, representative A/B frames and unresolved lighting interactions. Route structural defects to Model Design Critic and keep approved flat character art intact.

This Markdown definition relies on the media, software and permissions available in your session. Publication checks cover file contents. Live Claude Code invocation and media production have not been tested for this release.
