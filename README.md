# Tennis for Herdr

A layout for the [Herdr app](https://herdr.dev): your coding agents play tennis while they work. Five courts: hard (New York and Melbourne), grass, clay and indoor.

![Tennis](preview.png?v=4)

## Install

Ask your coding agent:

```
Read ~/.config/herdr-app/AGENTS.md, then add this layout: https://github.com/eduardafa/herdr-tennis
```

Or copy `layouts/`, `mods/` and `themes/` into `~/.config/herdr-app/`, merge `keys.json` into yours, then switch to it with `ctrl-shift-l`.

## Use

- Pick a court with the Hard (NY or MEL), Grass, Clay and Indoor buttons on the scoreboard, or a tennis theme in Settings. After installing, restart Herdr once so it loads the Melbourne theme.
- Each player wears its space's color, except on grass, where everyone wears white.
- An agent working with no partner on the other side rallies with a ball machine instead.
- Click a player, or an agent in the left panel, to jump to that agent; from another page this brings back the Terminals page.
- Hover over a player to see its model, program, what it's doing, its branch and when it started.
- Right-click a player, or an agent in the left panel, for its menu: go to it, peek at it, rename it, pin it to the top, split a shell beside it, or close it. A renamed agent shows its new name everywhere; renaming it to nothing goes back to its space's name.
- Agents in Rally and Challenge show how long they've been in that status in the left panel.
- Your name and a settings button sit under the Spaces list.
- The left panel groups your agents into Rally (working), Challenge (needs you), Ready and Point (finished). Each space below shows the same marker for its busiest agent.
- Click a section header, the Spaces header or a repo's arrow to fold it.

## GitHub

The third view, GITHUB, shows your open pull requests from the GitHub CLI (`gh`, signed in with `gh auth login`), in two tabs.

- **My PRs**: the PRs you wrote and the ones assigned to you, grouped by repository, most recently updated first. Each shows whether it's approved, has changes requested or is waiting on reviewers, its open review threads, merge conflicts, merge queue or auto-merge, and "Assigned to you" when someone else wrote it.
- **Review requests**: PRs waiting on your review, grouped by repository. People's PRs come first, longest waiting at the top; bot PRs (dependabot) fold under "N bot PRs". A "Code owner" badge marks the ones you were asked to review as a code owner.
- Both tabs group PRs by account (an organization or your own user), then by repository. Click Order to choose which accounts come first; the order is saved on each machine, so a work laptop can put the company first and a personal one your own repos.
- Ready PRs are solid cards with a green stripe on the left; drafts are faded, with a dashed outline and no stripe.
- Every PR shows its number, how long it has waited or when it was last updated, its size, its checks ("14/14 checks", red when any failed, amber while running) and labels. Click it to open it on GitHub; Copy branch copies its branch name.
- The VIEW switch counts your PRs, then review requests from people and from bots. It refreshes every 3 minutes, and Herdr notifies you when a person asks for a new review.
- When someone @mentions you (or a team you're on) on a pull request, Herdr shows a notification within a minute with who it was and what they wrote. Unread mentions also sit in a MENTIONS box at the top of the GitHub view; click one to open it and mark it read.

## Code changes

The fourth view, CODE CHANGES, shows what each agent changed.

- Pick an agent on the left (the focused one is picked for you). **Uncommitted** shows everything not committed in its worktree, new files included; **Turns** lists each time it worked, so you see exactly what that turn changed; **Committed** shows its branch's commits since `origin/main`, whole or one at a time.
- Turns are recorded in the background: Herdr snapshots the worktree when the agent starts working and when it goes idle, without touching your index or branches.
- A Claude Code agent's edits to files outside its space show too, in an amber OUTSIDE THIS SPACE list, with the exact changes.

## Resume Claude sessions

Press `cmd-shift-r` (or "Resume a Claude session" in the palette) for your recent Claude Code sessions with their title, last prompt, folder, branch and when they were last active. Enter or a click resumes one in a new tab in its folder's space; a running one takes you to it.

After your laptop restarts, Herdr notices the tabs that were running Claude and offers to resume them right where they were (Resume here, or Resume all).

## Post-its

Sticky notes for the things you'd otherwise stick on your laptop, kept in `~/.config/herdr-app/post-its.json`.

- Switch between your terminals and the notes board with the VIEW switch under the scoreboard, `cmd-shift-y` (which also puts the cursor in the add box), or "Toggle Post-its" in the command palette. TERMINALS counts the agent sessions and plain terminals in the space you're in; POST-ITS counts urgent and other open notes, and overdue ones.
- Type a note and press Enter. Click Options to pick its tags, due date (Today, Tomorrow, Friday, Next Mon or a calendar), whether it repeats and colour.
- Urgent notes are coral and priority notes orange; other notes take the colour you pick. Manage tags adds, renames and deletes your own tags.
- Click the pin in a note's top-right corner (or Pin in its editor) to keep it in a Pinned section at the top. The board groups the other notes into Overdue, Today, This week, Later and No date. Click a note to edit it, its box to mark it done.
- In a note's editor: add details (several lines), set it to repeat (every day, weekdays, every week or every month; finishing it makes the next one).
- Search notes, or filter by tag or colour, from the bar above the board; clicking a tag on a note filters by it too.
- Deleting a note or a tag, or clearing Done, shows Undo for 10 seconds.
- At 9:00 and 15:00 Herdr shows a reminder when notes are due today or overdue, and the Dock icon counts them.

What each animation means is in [RECIPE.md](RECIPE.md).
