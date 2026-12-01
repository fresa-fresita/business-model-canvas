# business-model-canvas

A Claude skill that builds a nine-block Business Model Canvas for a company or product from public sources. The output is a two-page plain black PDF with numbered sources, and any reasoned item is marked as inferred.

## Install

### Claude.ai

1. Go to the Releases page of this repo and download `business-model-canvas.zip`.
2. In Claude.ai, open Settings, then Capabilities, then Skills.
3. Choose Upload skill and select the zip file.
4. Turn the skill on.

### Claude Code

1. Clone this repo, or download the zip from Releases.
2. Put the folder in `~/.claude/skills/business-model-canvas/` for all projects, or in `.claude/skills/business-model-canvas/` inside one project.
3. Restart Claude Code.

## Use

Ask Claude for a Business Model Canvas for a company. The skill asks for scope and sources once, researches each block separately, and returns the PDF.

## Credit

The Business Model Canvas was created by Alexander Osterwalder and Yves Pigneur and is released by Strategyzer under a Creative Commons license. This skill is an independent tool that applies the framework and is not affiliated with or endorsed by Strategyzer.
