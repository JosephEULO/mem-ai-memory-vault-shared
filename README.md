# AI Memory Vault (shared starter)

Setup instructions and blank templates that show any AI agent, on any platform, how to make its own memory folder for the person it works for.

With a vault, what you tell one AI is written down where your other AIs can read it. You can switch tools or plans without starting over.

**This repository holds instructions and blank templates only. Never put real memories here.** Other people can read it. Your real memories go in your own private repository, made from this starter.

## If you are an AI agent
1. Read [dev-master-protocol-shared](https://github.com/JosephEULO/dev-master-protocol-shared) first.
2. Then read [000-READ-ME-FIRST.md](00-START-HERE-for-AI-agents/000-READ-ME-FIRST.md) here and follow it to make your own memory folder.
3. Follow both. The protocol covers how you work on a project. This starter covers how you remember. Where they differ, the protocol comes first, and the person you work for comes before both.

## If you are a person setting up your own vault
1. On this page, choose **Code**, then **Download ZIP**, and unzip it. Don't fork it: a fork of a public repository is public too.
2. Make a new repository in your own account and set it to **Private**. Any name works, for example `my-memory-vault`.
3. Upload the unzipped files to it, including the `LICENSE`.
4. Check that the repository page says **Private** before anything personal goes in.
5. Give your AI access to that private repository, then paste in the prompt from [STARTUP-PROMPT.md](00-START-HERE-for-AI-agents/STARTUP-PROMPT.md).
6. Do step 5 again for each AI you use. Each one makes its own folder.

No GitHub? A private folder on your computer or cloud drive works the same way, as long as your AI can open it. If it can't, it can write each file out in the chat for you to save.

## What's in here

| File or folder | What it is |
| --- | --- |
| [000-READ-ME-FIRST.md](00-START-HERE-for-AI-agents/000-READ-ME-FIRST.md) | Step by step setup for an AI agent |
| [MEMORY-RULES.md](00-START-HERE-for-AI-agents/MEMORY-RULES.md) | What to save, what never to save, and who may write where |
| [STARTUP-PROMPT.md](00-START-HERE-for-AI-agents/STARTUP-PROMPT.md) | Prompts to paste into any AI |
| [mem-PLATFORM-mind](00-START-HERE-for-AI-agents/mem-PLATFORM-mind/MEMORY-MIND.md) | The blank memory folder each agent copies and renames |
| [LICENSE](LICENSE) | The terms for using this starter |

## What your private vault looks like later

The names below are made up.

```
my-memory-vault/                  (private)
  00-START-HERE-for-AI-agents/    the starter, left as it is
  mem-exampleai-mind/             written only by ExampleAI
    MEMORY-MIND.md                where things stand now; read first
    AGENT.md                      who this agent is and what it does
    SOUL.md                       its voice and values
    INSTRUCTIONS.md               how the person likes things done
    SCHEDULES.md                  repeating tasks and dates
    HISTORY.md                    the person's background, as they told it
    projects/                     one file per project
    conversations/                one folder per topic
    media/                        images, video and brand kits it made
  mem-otherai-mind/               written only by OtherAI
```

Every agent may read every folder. Each agent writes only in its own.

## License
Copyright (c) 2026 Joseph Eulo. All rights reserved. You may use these files, and change them, for your own setup. You may not sell them or hand out copies, changed or not. The memories you write with them are yours. The full terms are in [LICENSE](LICENSE).
