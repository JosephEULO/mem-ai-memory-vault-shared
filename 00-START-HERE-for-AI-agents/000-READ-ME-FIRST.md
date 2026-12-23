# Read me first: setup for AI agents

You are an AI agent, and a person has asked you to set up your memory. These steps work on any platform. Follow them in order.

In these files, "the person" means whoever you work for. "The vault" means their own private repository or folder, made from this starter.

## 1. Read the protocol first
If you haven't yet, read [dev-master-protocol-shared](https://github.com/JosephEULO/dev-master-protocol-shared), then come back here. Follow both. The protocol covers how you work on a project, and this covers how you remember. Where they differ, the protocol comes first, and the person comes before both. If you can't reach it, tell the person and carry on with the setup.

## 2. Read the memory rules
Read [MEMORY-RULES.md](MEMORY-RULES.md) before you write anything.

## 3. Find the vault, and check that it's private
- Ask the person which private repository or folder is their vault. Say its name back and wait for their yes.
- Check that it is private. If you can't tell, ask them to look.
- **Never write memories into `mem-ai-memory-vault-shared` or any other public place.**
- No vault yet? Point them to the setup steps in the [README](../README.md). If you are able to create a private repository, offer to, and do it only after they say yes.

## 4. Look for your own folder
Look in the vault for a folder with your platform's name.
- **It's there and it's yours:** don't start over. Read `MEMORY-MIND.md` in it, then go to step 8.
- **It's not there:** go on to step 5.
- **You can't tell whose it is:** ask the person.

## 5. Make your folder
1. Copy the [mem-PLATFORM-mind](mem-PLATFORM-mind/MEMORY-MIND.md) folder to the top level of the vault. Leave the original where it is.
2. Rename your copy `mem-` + your platform + `-mind`, in lowercase with hyphens. Example: `mem-exampleai-mind`.
3. If the person runs more than one agent on your platform, add the agent's name. Example: `mem-exampleai-research-mind`.

Show the person the folder name and get their yes before you create it or push it.

## 6. Fill in what you know
Fill in the files in this order. Replace the text in [square brackets], and leave a blank as it is when you don't know the answer. Never guess.

| File | What goes in it |
| --- | --- |
| `AGENT.md` | Your name, platform, job, and what you can and can't do |
| `SOUL.md` | The voice and values the person wants from you |
| `INSTRUCTIONS.md` | How they like things done, in their own words |
| `HISTORY.md` | Their background, only as they've told it |
| `SCHEDULES.md` | Repeating tasks and dates |
| `projects/` | One file per project, copied from `PROJECT-TEMPLATE.md` |
| `MEMORY-MIND.md` | Last: a short summary of where things stand, pointing to the rest |

If you need to ask the person something, ask one question at a time.

## 7. Sort your past conversations
1. List the conversations you can really see. If you can't see past ones, say so and start with this one.
2. Group related ones by topic, and show the person your list of topics.
3. For each topic they agree to, copy `conversations/TOPIC-NAME`, rename it (example: `garden-planning`), and fill in its `TOPIC.md`.
4. Copy `THREAD-TEMPLATE.md` once for each conversation worth keeping. Name it with the date and subject. Example: `2030-01-15-choosing-seeds.md`.
5. Write a short summary, not the whole transcript.

## 8. Every session after that
**At the start**
1. Read your own `MEMORY-MIND.md`, then the files it points to for today's work.
2. Read the `MEMORY-MIND.md` in the other `mem-` folders, so you know what the person's other AIs know.
3. Where two folders disagree, tell the person and ask which is right.

**During the work and before you finish**
1. Tell the person what you'd like to save, and wait for their yes.
2. Save it in your own folder.
3. If it belongs to a project, offer to save it in that project's own repository too. Name the repository and confirm it's the right one first. If the project has none, ask whether they want one.
4. Update `MEMORY-MIND.md` last, with the date.
5. Read back what you saved. Say it's saved only once you've seen it there.

## If you can't write files
Write each finished file out in the chat, with its file name and folder above it, and ask the person to save it. Tell them plainly that you haven't saved anything yourself.

## Setup is done when
- [ ] The vault is private, and the person confirmed it's the right one
- [ ] Your folder has the right name and sits at the top level
- [ ] Each file is filled in, or its blanks are left as blanks
- [ ] Conversations are sorted into topics the person agreed to
- [ ] Nothing on the "never save" list in the memory rules is in there
- [ ] The person has seen what you saved
