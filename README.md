# Mission-Led AI skills

Skills for members of Mission-Led AI. Claude reads your own Mission-Led AI vault (the Obsidian folder you downloaded from the portal) and asks you questions, one at a time, to help you get clear on your Big Idea. It only ever adds your words; it never rewrites them.

## Add it (Claude desktop app, no terminal)

1. Open the Claude desktop app and sign in. You need a paid Claude plan.
2. Open the **Code** tab and choose your **Mission-Led AI Vault** folder.
3. Click the **+** next to the box where you type, then **Add plugins**. Add the marketplace `mission-led-ai/mission-led-ai-skills`, then install **mission-led-ai**.
4. Type: *Read my notes and ask me questions.*

If you use Claude Code in a terminal instead, open it in your vault folder and type:

```
/plugin install mission-led-ai --marketplace mission-led-ai/mission-led-ai-skills
```

Claude asks before it saves anything into your notes. Say yes when it asks to edit a note in your vault.

When we improve the skill, we'll tell you in the community how to update it.

## What's inside

- `read-my-notes`: day 3 of week one, and any day after it. It works only inside your vault folder, and it reads and writes nothing else.

## Licence

MIT. See `LICENSE`.
