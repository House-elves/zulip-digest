# What's new

What changed for you in each version of the Zulip elf, newest first. The desk shows the parts that are new when it offers you an
update.

## 1.10.0

- A run that read your messages but couldn't sum them up (the coding agent failed or gave no answer) is now recorded as
  failed: the tab says why above the topics, the run list marks it "(failed)", and the desk shows the run failed. Before,
  it looked like a normal run that just had no summaries. Its messages are still there to read.

## 1.9.0

- Find out can look in one of your open PRs instead of the repo's default branch: once a repo is in the box, a choice
  lists your open PRs there (your one PR is picked when there's only one). What a conversation asks about is often only
  in the PR it's about. Only your own PRs are offered.

## 1.8.1

- When Find out in my repos picks one of your organizations' repos, rather than one you maintain, it puts it in the box
  and waits for your Find out click: anyone in the organization may own that repo.

## 1.8.0

- Find out can look in your organizations' repos too, not only the ones you maintain. A chat in the smallrye stream about
  the website can be looked up in smallrye's website repo. Your organizations are the owners in the GitHub elf's scope.
- A suggested reply names the repo the conversation is about, and no longer falls back on one of yours just because it's listed.
- A repo the conversation points at, outside your organizations, has a **Use it** button instead of you typing it.

## 1.7.0

- New: voice input. 🎤 next to your reply: say it, and the words go in at the cursor, for you to read before you send. The desk listens, with your browser's speech recognition or Whisper on its
  machine. Needs Elf Desk 0.6.42.

## 1.6.0

- Digests and suggested replies ask the coding agent you choose: Claude Code, Codex or pi, under **Coding agent** in its settings (the runner's choice unless you pick one). Each is asked with no tools. It needs runner 0.43.0; with an older runner it asks Claude Code as before. Find out still uses Claude Code.

## 1.5.0

- Find out in my repos: no need to type a repo first. Claude picks the one of your repos likeliest to answer the
  [brackets], and the agent looks there. Your repos are the GitHub elf's Repos I maintain.
- The repo box suggests your repos as you type.

## 1.4.0

- Find out: when a suggested reply leaves something open, an agent looks it up for you. Needs runner 0.5.7 or newer.

## 1.3.3

- Reply sits next to Done, at the right of the topic's line.

## 1.3.2

- Behind the scenes: the conversation goes to Claude in a clearer form, with your own messages marked.

## 1.3.1

- Fixed: your messages in a conversation are recognised by your account, not your name.

## 1.3.0

- Suggested replies sound like you: set How you write in its settings.

## 1.2.0

- Reply from the tab: Claude suggests a reply, you edit it, and Send asks you first.

## 1.1.0

- See what Claude cost for each run, and this month's total.

## 1.0.0

- Sums up what was said in your Zulip streams and DMs, per topic, in its own tab.
