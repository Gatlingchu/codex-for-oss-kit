# Prompt for Codex

Open Codex inside your repo folder, attach the form page and the terms, then paste the block below. Replace `[REPO URL]`.

```
You are helping me apply to Codex for Open Source: openai.com/form/codex-for-oss

1. Open the form and the program terms. List every field and its character limit.
2. Read my repo: [REPO URL]. Collect stars, forks, downloads, dependents, commits, releases, and merged PRs from the last 90 days. Keep a source link for each number.
3. Check my role from the commit history. If I don't look like a primary or core maintainer, tell me and stop.
4. Ask me, one at a time, only what you can't find: name, email, org ID, what slows me down, next 2 milestones.
5. Draft every answer using both pages. Stay under each limit and keep the numbers first.
6. Show me a table: claim -> source. Delete any claim without one.
7. Wait for my "OK". Then fill the form.
8. Stop before Submit. I press it myself.

Never invent users, numbers, or links. Never buy, fake, or inflate anything. Never ask for my password or API key.
```

## Follow-up prompts

- "Cut answer 1 to 480 characters. Keep every number."
- "Read it as a skeptical reviewer. What is unclear or unproven?"
- "List the 5 fixes that would make this repo easier to judge in 30 seconds."

## Repo clean-up prompt

```
Audit this repo as a new contributor. Report missing README sections, license, setup steps, CONTRIBUTING, SECURITY, and unreviewed PRs. Propose small fixes. Show me each diff before you commit.
```

## Prompts for the next 6 months

- **PR review:** "Review this diff for bugs and breaking changes. Cite file and line. Skip style."
- **Triage:** "Group open issues by cause. Flag duplicates. Draft a reply for each group, but post nothing."
- **Release:** "Write the changelog from commits since the last tag. Mark breaking changes first."
- **Security:** "List inputs that reach the file system or shell. Show how each one is validated."

Run them on a branch and read every diff.

## If the agent gets stuck

| Problem | Fix |
|---|---|
| It can't open the form | Ask for the answers as text and paste them yourself. |
| It guesses a number | Delete it or give it the source. |
| Answer is too long | Cut the story, keep the numbers. |
| It can't find your Org ID | Copy it from platform settings. |
| It wants to press Submit | Say no. You send it. |
