# Copilot instructions

Custom instructions give AI coding agents reusable guidance about a project or your preferences, so you don't have to repeat it in every prompt. They are Markdown files. The agent harness determines which files it reads.

See the [VS Code custom instructions guide](https://code.visualstudio.com/docs/agent-customization/custom-instructions) for details.

## Project level instructions

Keep project-specific agent guidance in the repository so it can be reviewed and version controlled. Choose **one** canonical file for each project-wide rule rather than keeping **duplicate** copies in multiple instruction files.

| File                                          | Purpose                                                                       |
| --------------------------------------------- | ----------------------------------------------------------------------------- |
| `AGENTS.md`                                   | General project instructions supported by multiple agent harnesses.           |
| `.github/copilot-instructions.md`             | Project-wide instructions for GitHub Copilot.                                 |
| `.github/instructions/<name>.instructions.md` | Targeted instructions, optionally scoped to files with `applyTo` frontmatter. |

Use `AGENTS.md` for shared agent guidance when the project supports multiple harnesses, or `.github/copilot-instructions.md` for Copilot-specific guidance. Keep human-facing documentation in project docs and link to it from instructions when useful; don't duplicate the same rules in both places.

For example, `.github/instructions/python-tests.instructions.md` can apply only to test files:

```markdown
---
applyTo: 'tests/**/*.py'
---

Reuse the existing test fixtures and run the relevant test file after making changes.
```

`AGENTS.md` and `.github/copilot-instructions.md` are plain Markdown and don't need frontmatter. Check which formats your chosen agent harness supports before relying on a file.

Write instructions as concise, actionable rules: name the relevant paths, tools, or commands, and include only guidance that is not already enforced elsewhere. Instructions guide the agent but do not replace tests or code review.

## Global instructions

Copilot also supports user-level instructions that apply across projects:

| Location                                         | Purpose                                                                                    |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `~/.copilot/copilot-instructions.md`             | General personal guidance.                                                                 |
| `~/.copilot/instructions/<name>.instructions.md` | Modular personal instructions, such as `~/.copilot/instructions/my-title.instructions.md`. |

These are harness-specific files stored in your home directory. They are separate from VS Code profile instructions and do not roam through VS Code Settings Sync.

### Open and edit instructions folder

Open the personal instructions folder in VS Code to edit these files:

```sh
code ~/.copilot/instructions/
```

### Edit instructions file in VS Code


1. Open the Command Palette and run **Chat: Open Customizations**. You can also select **Open Customizations** in the Chat view.
2. Select the **Instructions** tab.
3. Use the `+` button beside **User** or **Workspace** (project) to create instructions at that scope.
4. Add concise, actionable guidance and save the file.

VS Code may offer to **sync** instructions to your account - you can also manage this with **Settings Sync: Configure** in the Command Palette by selecting **Prompts and Instructions**.

For more on supported files, syntax, and activation, see the [custom instructions reference](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference).
