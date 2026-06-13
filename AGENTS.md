# AGENTS.md

## Cursor Cloud specific instructions

### Current repository state (read this first)

This repo is currently a **skeleton with no application code**. The only tracked
files are `README.md` plus three **empty 0-byte placeholder files** named
`backend`, `database`, and `frontend` (they are regular files, not directories).
There are no dependency manifests (`requirements.txt`, `package.json`, etc.), no
source files, no tests, and no scripts. As a result there is nothing to build,
run, lint, or test yet.

### Intended stack (per `README.md`)

- Backend: Python (Flask), REST APIs
- Database: MySQL (Users + Complaints tables)
- Frontend: React

### Base environment

- Python 3.12 and `pip` are available.
- Node 22 and `npm` are available.
- MySQL is **not** installed in the base image; install/run it (or use a
  container) once a schema/backend that needs it exists.

### When code is added

The update script is guarded: it installs Python deps if a `requirements.txt`
appears (root or `backend/`) and Node deps if a `package.json` appears (root or
`frontend/`). Once real source/manifests land, replace the guards with the real
install/run commands and document the dev/test/lint commands here.
