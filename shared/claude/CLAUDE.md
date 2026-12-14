@~/.claude/RTK.md

## Machine-wide doctrine
Canonical in the AIOS vault (`~/code/aios-vault/AIOS/Systems/`), layer-neutral, no private content. Edit each rule in its own file only; history lives in `doctrine-changelog.md` there, which is not imported.

@~/code/aios-vault/AIOS/Systems/effort-table.md
@~/code/aios-vault/AIOS/Systems/reasoning-doctrine.md
@~/code/aios-vault/AIOS/Systems/ponytail-amendment.md
@~/code/aios-vault/AIOS/Systems/plan-recon-amendment.md
@~/code/aios-vault/AIOS/Systems/ask-protocol.md
@~/code/aios-vault/AIOS/Systems/tmp-is-ram.md

## AIOS brain vault
The AIOS brain vault lives at `~/code/aios-vault` (run `claude` from there, or use the `aios` alias, to auto-load it via its `CLAUDE.md` + SessionStart hook). From other directories, read `~/code/aios-vault/CLAUDE.md` on demand ONLY when the task is personal or AIOS work — do not pull it into unrelated coding sessions.

**Look it up before re-deriving.** In a repo the vault maps, before working out a convention, gotcha or past decision from scratch, run `sh ~/code/aios-vault/AIOS/Systems/aios-lookup.sh <term> [term...]` (`--decisions` lists decisions). It returns a few `path:line` hits from this repo's own layer only; read just the lines it names. In an unmapped repo it refuses; that is expected.

## herdr space names
Inside herdr (`HERDR_ENV=1`), keep this session's name in the herdr Spaces list current. Outside herdr, or in a subagent, skip all of this.
- After the first request, and again when the topic clearly changes, rename the space to a 2-4 word topic in title case: `herdr workspace rename "$HERDR_WORKSPACE_ID" "<topic>"`.
- Check before you rename. Read the current name with `herdr workspace get "$HERDR_WORKSPACE_ID"` (`label`) and Claude's title with `herdr pane get "$HERDR_PANE_ID"` (`terminal_title_stripped`). Rename only when the current name is the folder name (the basename of the working directory), that title, or a name this session set. Any other name was given by hand: leave it alone for the rest of the session.
- A failed rename gets no retry and no mention.
