# 07_PROMPT_CHEATSHEET.md — copy-paste prompts for every situation

Always attach/paste `AGENT_RULES.md` first in a new chat.

## 1. Standard packet prompt
```
You are generating files for the project Campfire. I do not code. Follow the attached AGENT_RULES.md exactly, including the output format (### FILE: path + one complete code block per file).

TASK: <Task line from the packet>
FILES TO CREATE: <Creates list from the packet>
Use the attached contract files for all names, fields and endpoints.
```

## 2. Reply was cut off
```
Continue from NEXT FILE. Same format. Output complete files only.
```

## 3. A file was shortened or skipped
```
You skipped or shortened <path>. Output the COMPLETE file again with no omissions and no "rest unchanged" comments.
```

## 4. Something failed when I ran it
```
Project Campfire. Follow AGENT_RULES.md. When I <what you did>, I got this error:
<last ~20 lines of the error>
This is the file involved:
<paste the file>
Relevant contract (attached): <file name>
Output the corrected COMPLETE file(s) only. If the cause is a different file, tell me which one in one line and stop.
```

## 5. Change request on an existing file
```
Project Campfire. Follow AGENT_RULES.md. Change this file as follows: <one clear change>. Keep everything else the same and keep names matching the contract. Output the COMPLETE updated file.
<paste file>
```

## 6. Check generated code against the contract (cheap review, do before committing big packets)
```
Review these files against the attached contract. List ONLY mismatches: wrong names, missing fields, missing room_id filters, missing role checks, missing comments. Max 10 bullets. Do not rewrite anything.
<paste files>
```

## 7. Learn from a file (for your learning blocks)
```
Explain this file to a beginner in plain words: what it is for, then each function in one or two sentences, then how it connects to the rest of Campfire. Max 300 words. Then ask me 3 questions to test my understanding.
<paste file>
```

## 8. Switch to a different free model mid-project
```
Project Campfire. Follow AGENT_RULES.md. I am continuing work started in another tool. Do not redesign anything. Everything you need is in the attached contract files and the code files I paste. Task: <packet task>.
```

## 9. Backend and frontend disagree (frontend gets a 422 or missing field)
```
Project Campfire. The frontend sends this request: <paste from browser Network tab>
The backend replies: <paste response>
Contract excerpt (attached): contract/04_api.md
Which side is wrong according to the contract? Then output the corrected COMPLETE file for that side only.
```

## 10. Changing the contract (rare; do it deliberately)
1. Edit the contract file yourself (small text change).
2. Write the change in `05_PROGRESS_LOG.md` under "Contract changes".
3. Use prompt 5 for each affected backend file, then each affected frontend file (types.ts first).
4. Run `pytest` and click through the affected pages.

## 11. Ask for a hint, not code (when you want to learn)
```
Do not write the full solution. Explain the idea behind <thing> in 5 lines and show a tiny example unrelated to Campfire.
```

## Where to find errors quickly
Backend errors: the terminal running `uvicorn`. Frontend errors: browser DevTools → Console (F12) and Network tab (click the failing request to see the response). Test errors: the last lines of `pytest` output.
