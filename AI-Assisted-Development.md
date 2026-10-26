AI assisted contributions to SWIG are welcome. The rules, including how to disclose AI help in commits, are in
[CONTRIBUTING.md](https://github.com/swig/swig/blob/master/CONTRIBUTING.md) and
[AGENTS.md](https://github.com/swig/swig/blob/master/AGENTS.md) in the repository. This page only collects practical
setup tips for particular tools. It is community maintained, so please edit it when your tool changes.

## What your tool reads

SWIG keeps its agent instructions in `AGENTS.md` and its skills in `.agents/skills/`. Symlinks in
`.claude/skills/` and `.github/skills/` point at the same skills. On Windows run
`git config --global core.symlinks true` before cloning so the symlinks work.

| Tool | Instructions | Skills | Setup needed for SWIG |
|---|---|---|---|
| Claude Code 2.1.277 or later | `AGENTS.md`, but only if there is no `CLAUDE.md` or `CLAUDE.local.md` | `.claude/skills/` | None. If you keep a personal `CLAUDE.local.md`, make `@AGENTS.md` its first line. Alternatively set **Project instructions** to `claude-md-and-agents-md` in `/config` |
| GitHub Copilot: VS Code chat, CLI, cloud agent, code review on GitHub.com | `AGENTS.md` | `.agents/skills/`, `.claude/skills/` or `.github/skills/` | None. VS Code chat needs `chat.useAgentsMdFile`, which is on by default |
| GitHub Copilot Chat in JetBrains, Visual Studio, Eclipse or Xcode | `.github/copilot-instructions.md` only, which SWIG does not have | Agent mode in JetBrains and Visual Studio: as above | Start each session with "Read AGENTS.md first" |
| Cursor | `AGENTS.md` in the root and subdirectories, plus `.cursor/rules/` | `.agents/skills/` (also `.claude/skills/` for compatibility) | None |
| OpenAI Codex CLI | `AGENTS.md` from the repository root down to the current directory | `.agents/skills/` | None |
| Gemini CLI | `GEMINI.md` only, by default | `.agents/skills/` | Add `"context": {"fileName": ["AGENTS.md", "GEMINI.md"]}` to `~/.gemini/settings.json` |
| Aider | Nothing automatically | None documented | Run `aider --read AGENTS.md`, or add `read: AGENTS.md` to your `.aider.conf.yml` |
| Others listed on [agents.md](https://agents.md/), such as Amp, Zed, Junie, OpenCode and Windsurf | `AGENTS.md` | Amp: `.agents/skills/` and `.claude/skills/`. Others: see your tool's docs | Usually none |

Last checked: 2026-10.

## Turn off your tool's coauthor trailer

SWIG never accepts an AI `Co-authored-by` line. Several tools add one, or a similar trailer, by default. Turn it off. If
your tool lets you set the attribution text, set it to your `Assisted-by:` line instead.

- **Claude Code**: nothing to do. It reads AGENTS.md, whose rules override its default `Co-Authored-By` line. Only if it
  still adds one, for example when a `CLAUDE.local.md` stops it reading AGENTS.md, set `attribution.commit` in
  `.claude/settings.local.json` to your `Assisted-by:` line.
- **GitHub Copilot CLI**: set `"includeCoAuthoredBy": false` in `~/.copilot/settings.json`, or run
  `/settings includeCoAuthoredBy false` in a session.
- **VS Code**: leave `git.addAICoAuthor` at `off`, which is the default.
- **Cursor**: turn off **Cursor Settings > Agent > Attribution** (**Git & PRs > Attribution** from Cursor 3.11).
  Otherwise it adds a "Made with Cursor" trailer.
- **Aider**: use `--no-attribute-co-authored-by --no-attribute-author --no-attribute-committer`. The last two stop
  Aider adding "(aider)" to your name instead.
- **Amp**: in `~/.config/amp/settings.json` set `"amp.git.commit.coauthor.enabled": false` and
  `"amp.git.commit.ampThread.enabled": false`.
- **Any other tool**: check `git log -1 --format=%B` after its first commit.

These settings only switch attribution off, so add the `Assisted-by:` line yourself or check that your agent did. The
repository hooks catch the common mistakes whatever tool you use. Enable them once per clone with
`git config core.hooksPath Tools/git-hooks`.

## A workflow that works well for SWIG

- Start from an issue or from a minimal `.i` file that reproduces the problem.
- Ask the agent to read `AGENTS.md` and the matching skill in `.agents/skills/` before it changes anything.
- Write or extend a regression test in `Examples/test-suite/` first. Check that it fails before the fix.
- Keep the change to one topic. Do not let the agent reformat or tidy unrelated code.
- Run the tests that CONTRIBUTING.md lists for your kind of change. A change to the SWIG core needs the full test suite
  of as many target languages as you can install, plus a comparison of the generated code before and after the change.
- Review the whole diff yourself before you commit. Ask the agent to explain any part you do not follow.
- Commit yourself, or check every commit message the agent writes.
- Push to your own fork first and let its CI pass. Then open the pull request and write the description yourself.

## Useful prompts

```text
Read AGENTS.md and .agents/skills/swig-test/SKILL.md. Reproduce issue #NNNN as a new test case
in Examples/test-suite and show me that it fails. Do not change any SWIG source yet.
```

```text
Run ./preinst-swig -c++ -python -debug-module 1 -debug-quiet reproducer.i and explain the parse
tree for class Foo. Then rerun with -debug-tmsearch and tell me which typemap is used for the
'const std::vector<int> &' parameter and why.
```

```text
Explain this typemap line by line: which C++ types it matches and what each special variable
($1, $input, $result) expands to in the generated wrapper.
```

```text
Check my branch against .agents/skills/swig-contribute/SKILL.md. List what I still need to test,
then check the commit messages and CHANGES.current. Report only. Do not change anything.
```

## Links

- [CONTRIBUTING.md](https://github.com/swig/swig/blob/master/CONTRIBUTING.md): the
  contribution rules, including "Using AI tools"
- [AGENTS.md](https://github.com/swig/swig/blob/master/AGENTS.md): instructions for AI agents
- [.agents/skills/](https://github.com/swig/swig/tree/master/.agents/skills): task skills for testing,
  debugging, docs, conventions and contributing
- [Getting Started](https://github.com/swig/swig/wiki/Getting-Started): packages needed to build and test SWIG
- [Building SWIG from git](https://swig.org/svn.html)
- [LLVM AI Tool Use Policy](https://llvm.org/docs/AIToolPolicy.html): useful background on AI assisted contributions
