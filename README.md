# fix-ai-slop-text

An AI skill to rewrite and evaluate any text to sound like a human.

The skill is in [`SKILL.md`](fix-ai-slop-text/skills/fix-ai-slop-text/SKILL.md). It has nine rules, a method and examples, and it works on any general text for readers, from a label to a long article. It rewrites a text or says whether it sounds like AI, and it keeps the meaning.

Longer lists are in [`references`](fix-ai-slop-text/skills/fix-ai-slop-text/references), and test cases are in [`evals.json`](fix-ai-slop-text/skills/fix-ai-slop-text/evals/evals.json).

## Install from GitHub (syncs automatically)

1. In a terminal, add the repository and install the skill:

   ```bash
   claude plugin marketplace add MarcelDanz/fix-ai-slop-text
   ```

   ```bash
   claude plugin install fix-ai-slop-text@fix-ai-slop-text --scope user
   ```

2. Turn on auto-update, which is off by default for third-party sources. In `~/.claude/settings.json`, add `"autoUpdate": true` to the `fix-ai-slop-text` entry, keeping your other settings:

   ```json
   {
     "extraKnownMarketplaces": {
       "fix-ai-slop-text": {
         "source": { "source": "github", "repo": "MarcelDanz/fix-ai-slop-text" },
         "autoUpdate": true
       }
     }
   }
   ```

3. Start a new session.

Claude Code checks for new commits in the background, up to about 10 minutes after the first message of an interactive session. The update applies at the next session start.

The official docs do not say whether this background check behaves the same in the desktop app. If the skill stays old, run:

```bash
claude plugin marketplace update fix-ai-slop-text
```

```bash
claude plugin update fix-ai-slop-text@fix-ai-slop-text
```

## Install from a local clone

Run these from the folder of the repository:

```bash
claude plugin marketplace add "$PWD"
```

```bash
claude plugin install fix-ai-slop-text@fix-ai-slop-text --scope user
```

The skill is read from the folder, so edits and `git pull` take effect in the next session. Pulling is up to you. Keep the folder where it is.

## Install without sync

Copy the folder `fix-ai-slop-text/skills/fix-ai-slop-text` into `~/.claude/skills`, or into `.claude/skills` of one project. Remove that copy if you install the plugin later, or the skill is listed twice.

## Use

Ask Claude to make a text sound less like AI, or type the command and add your text:

- installed as a plugin: `/fix-ai-slop-text:fix-ai-slop-text`
- installed as a copy: `/fix-ai-slop-text`

## Turn it off

```bash
claude plugin disable fix-ai-slop-text@fix-ai-slop-text
```

## If `claude` is not found

The desktop app does not put `claude` on your `PATH`. Install the Claude Code command-line tool first.

## References

This skill took inspiration from the copywriting and copy-editing skills in [marketingskills](https://github.com/coreyhaines31/marketingskills) by Corey Haines. For comprehensive marketing skills, check out that repository.
