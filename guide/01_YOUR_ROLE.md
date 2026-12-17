# 01_YOUR_ROLE.md — what YOU do in this project

You do **not** write code. You are the **project manager, integrator, tester and student** of the project. AI agents write every file. You make sure the right files go in the right places, run them, test them, fix problems by asking the agent, and understand the result well enough to explain it in an interview.

## Your 5 jobs
| Job | What it means in practice |
|---|---|
| **1. Feed** | Open the next packet in `06_WORK_PACKETS.md`, copy the prompt, attach the listed files, send to a free AI model. |
| **2. Save** | Create each file at the exact path the agent prints (`### FILE: path`). Paste the code in whole. Do not edit it by hand. |
| **3. Run and test** | Run the packet's check (a command or a click in the browser). Run `pytest` after backend packets. |
| **4. Repair** | If something fails, use the FIX prompt: paste the last ~20 lines of the error plus the file involved. Never paste the whole project. |
| **5. Learn and track** | Do the day's learning (02_LEARNING_GUIDE.md). Commit to Git. Tick the packet off. Write 3 lines in your log. |

## What you never do
- Never ask an agent for "the whole app" or "the whole backend". One packet per chat.
- Never edit generated code by hand "just a bit". If it needs a change, ask an agent for the complete corrected file (hand edits make later fixes confusing).
- Never change a name in the contract (a table, field or endpoint) without updating the contract file first. Names must match across chats.
- Never commit `.env`, `venv/`, or `node_modules/`.
- Never skip the check at the end of a packet; a broken packet will break the next three.

## The 12-step packet loop (10 to 40 minutes each)
1. Open `05_PROGRESS_LOG.md` and find the next unchecked packet.
2. Open its section in `06_WORK_PACKETS.md`.
3. Start a **new chat** in a free AI tool.
4. Paste `AGENT_RULES.md`, then the standard prompt with the Task and Creates lines filled in.
5. Attach or paste the listed contract files and earlier code files.
6. Wait for the reply. If it's cut off, say: `Continue from NEXT FILE. Same format.`
7. For each `### FILE:` block, create the file at that path in VS Code and paste the code.
8. Run the packet's **Check**.
9. If it fails: FIX prompt (max 3 rounds). Still failing? Start a fresh chat with a different free model and give it the contract plus the failing file.
10. Run `pytest` (backend packets) or open the page in the browser (frontend packets).
11. `git add .` then `git commit -m "<packet commit message>"`, then `git push`.
12. Tick the packet in the log. Close the chat.

## Working with free models and limits
- **Why packets are small:** each one fits one reply, so a limit hitting mid-packet costs you at most one chat.
- **Rotate tools:** keep two or three free AI chat tools open. When one says "limit reached", move to the next; no information is lost because everything the agent needs is in the files you attach.
- **Save your own prompts:** keep the filled prompt of each packet in a text file in `docs/prompts/` (optional) so you can resend it to another model.
- **Prefer larger-context free tools** for packets with many attachments (B13, B14, and most F-packets).
- **Keep a "last good state"**: commit after every passing packet so you can always go back (`git restore .` undoes unwanted changes since the last commit).
- **Do two packets while a limit resets**: do your learning block, or the next packet on a different tool.

## How to check you are on track each day
End of day: (a) all planned packets ticked, (b) `pytest` green or the new pages work in the browser, (c) committed and pushed, (d) you can answer the day's "explain it" questions in 02_LEARNING_GUIDE.md out loud.

## Time budget
Full plan: about 6 hours/day = 2 h learning + 3 h packets and testing + 1 h git, notes, buffer.
Minimum plan (about 4 hours/day): 1 h learning, 3 h packets. The schedule has a buffer day (Day 12) and a cut list (03_SCHEDULE_15_DAYS.md) for when you fall behind.

## Decisions you own
- Which free AI tools to use.
- Whether to cut features when behind (follow the cut order, don't improvise).
- Approving any change to the contract. If you change it, edit the contract file and tell every later chat by attaching the updated file.

## Be honest on your resume
You designed the product and architecture, wrote the specifications, built it with AI agents, tested it, and deployed it. That is a legitimate and increasingly common way to work. Use the wording in `10_RESUME_AND_README.md`, and learn enough (02_LEARNING_GUIDE.md) to explain every part when asked.
