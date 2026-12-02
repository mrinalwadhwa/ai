# AI

Skills, expertise, and configuration for working with AI agents.

## Install skills

```sh
npx skills add mrinalwadhwa/ai#main --skill save-conversation --skill resume-conversation --skill tinyfish-search --skill bing-search --agent claude-code codex --global --yes
```

## Install configuration

```sh
./configuration/install --conversation-continuity
```

Install both conversation skills first; the lifecycle checks invoke them by name.

The [Pi web instructions](configuration/pi-web-instructions.md) describe the
fallback order for sessions without built-in web tools.

## Update and check the installation

```sh
./configuration/update --conversation-continuity
./configuration/doctor --conversation-continuity
```

`update` installs the managed skills for Claude and Codex from each manifest's source branch and verifies them against the checkout before removing anything retired from those clients. It then installs the configuration and runs the doctor. Managed skill changes must be committed on that branch and available from the source repository. The command does not update the Git checkout itself.

The install command above also installs TinyFish. Use the skills CLI to update
TinyFish. The configuration updater manages Bing and retires its old `search`
skill when the installer can verify its provenance.

`doctor` is read-only. It checks the installed instructions, expertise registry, skill contents and provenance, retired skills, lifecycle controller, and Claude and Codex hooks.

[`configuration/skills.json`](configuration/skills.json) records the source branch and directory for each managed skill. A retired entry records its former directory, replacement, and recognized source repositories; those fields determine whether `update` may remove it.

The skills CLI discovers `skills/<name>/SKILL.md` through its `name` and `description` frontmatter. Global installation places the skill in `~/.agents/skills/<name>/`, which Codex discovers, and links it from `~/.claude/skills/<name>/` for Claude. The CLI records GitHub source provenance in `~/.agents/.skill-lock.json` (or `$XDG_STATE_HOME/skills/.skill-lock.json` when set). Add new managed skills to the manifest so `update` installs them and `doctor` verifies their contents and provenance.

A Claude session that invoked a retired skill can retain its definition after the installed skill is removed. Save the conversation, start a new session, and resume it instead of modifying the old transcript.

The optional flag installs lifecycle checks for top-level Claude and Codex sessions. A new or cleared session conditionally loads matching Project Conversation state. A save check runs after the first turn, then after eight later turns or 45 minutes, and after compaction. Claude also requests checks at 70% and 85% context use when it does not already have a custom status line. Turn and time intervals start when the preceding check finishes, not when it starts.

After compaction in a project with saved conversations, the Codex hook can use
the active session transcript to surface recent user requests. It treats those
excerpts as historical context and reports when the transcript is unavailable.

Automatic checks are silent when they succeed or make no changes. Cadence triggers an evaluation, not necessarily a checkpoint. Recoverable live state is never saved. Unfinished discussion is saved only when the session is intentionally pausing or visible context is at risk.

Each save check tells a long-running session to reload the installed save skill before acting. Managed Project Conversation files are published through the skill's bundled publisher rather than separate Write or Edit calls. A needed checkpoint uses one snapshot call and one publish call, with the request passed from memory over stdin. The controller, skill, and publisher must declare the same publication protocol; an incomplete or mismatched installation stops without changing conversation files.

Checks follow the project associated with the session's working directory. The controller resolves a `main/` durable checkout from its workspace container and from linked worktrees. For work deliberately conducted across another project, use an explicit save or resume request to name that project.

The checks are best-effort. An interrupt or client crash can occur before a Stop hook runs. Save checks remain pending while the client reports plan mode and run after plan mode ends.

Automatic first-save bootstrapping requires a Git checkout or an existing managed Conversation Index. Use an explicit save request for a new non-Git directory.

The installer preserves unrelated Claude and Codex hooks. Review and trust the installed Codex definitions with `/hooks`. Set `AGENT_CONVERSATION_CONTINUITY=off` to disable the controller for a process, or `force` to run it in bypass-permission mode. Optional threshold overrides live in `~/.agents/conversation-continuity.json`:

```json
{
  "save_every_turns": 8,
  "save_every_minutes": 45,
  "context_thresholds": [70, 85]
}
```

The controller records one metadata-only JSON event for each completed check that it requests under `~/.agents/state/conversation-continuity/events/`. Events include the trigger causes, duration, and whether the Conversation Index changed. They do not include prompts, responses, or saved conversation content.

## Skills

| Skill | Use |
|-------|-----|
| [save-conversation](skills/save-conversation/SKILL.md) | Save the visible agent session as durable Project Conversation state |
| [resume-conversation](skills/resume-conversation/SKILL.md) | Load saved Project Conversation state without changing project files |
| [tinyfish-search](skills/tinyfish-search/SKILL.md) | Search and fetch through TinyFish when the built-in tool is unavailable or fails |
| [bing-search](skills/bing-search/SKILL.md) | Search through Bing using agent-browser |
