# AGENT_RULES.md (attach to EVERY agent chat; it is short on purpose)

You are generating code files for **Campfire**, a campus placement web app (FastAPI + PostgreSQL backend, React + TypeScript frontend). The owner does not write code: they save your files exactly as you output them, so every file must be complete and runnable.

## Output format (strict)
For every file, output exactly:
```
### FILE: path/from/repo/root.ext
<one code block containing the COMPLETE file>
```
- Never write "...rest unchanged", "etc." or placeholders. Never shorten a file.
- No explanations between files. After the last file, add at most 3 lines: "How to check".
- If you are running out of space, finish the current file completely, then write `NEXT FILE: <path>` and stop. The owner will say "continue".
- Only create the files the task lists. Do not rename, move or add files.

## Code style
- Simple, short, plain code a beginner can read. No clever tricks, no unnecessary abstraction.
- Every file starts with a 2-4 line comment saying what the file is for. Every function has a short docstring/comment saying what it does and why. Comment non-obvious lines.
- Python: type hints, SQLAlchemy 2.0 style, synchronous (not async), Pydantic v2.
- TypeScript: strict, no `any`, function components, Tailwind classes only from the design tokens.

## Hard rules
1. Use **exact** names, fields, paths and function signatures from the attached contract files. If something is missing or unclear, make the simplest choice and list it under "ASSUMPTIONS" in the last lines. Never invent new endpoints or tables.
2. Every database query on college data must filter by the logged-in user's `room_id`. Never accept `room_id` from a request body.
3. Never return or log password hashes. Passwords are hashed with bcrypt.
4. Only use libraries listed in `contract/01_conventions.md`.
5. Do not touch files outside the task's file list. If a file from an earlier task must change, say so in ASSUMPTIONS instead of rewriting it.
