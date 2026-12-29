# Engineering assessment — Rekah Ledger

A small donation ledger: campaigns, pledges, and disbursements. You will work on a
scenario that resembles our real work, not a puzzle.

**Time budget: as shown on your assessment page.** It includes reading the tasks,
setting up the project, and opening your pull request. Do not over-engineer. We would rather see a clear decision than a complete feature.

---

## AI policy — read this first

**AI tools are allowed and expected.** Use whatever assistant you normally use.

In your pull request, add a short **Tools used** section: which tools, and what you
used them for (scaffolding, debugging, tests, nothing). You will not be penalised for
using AI. You will be assessed on whether you verified what it gave you.

> You may use AI assistants and documentation during this exercise. After you submit,
> we will ask you to walk us through your solution and make a small change live.
> Please do not get help from another person.

---

## Your assessment

Your assigned modules and time budget are shown on your assessment page. Do the
modules listed there — you do not choose a track and you do not pick a level.

Every technical assessment includes **Module A**. Use only the module files listed on
your assessment page. The repository contains other task files; ignore the ones you
were not assigned.

---

## How you will be assessed

We read your diff, not the boilerplate, and we look at six things: **judgment and
decomposition**, **debugging**, **verification**, **code quality and review**,
**communication**, and **how you directed and checked the AI you used**. Weighting
differs by the role you applied for.

After you submit, a 30-minute conversation: you explain your work, we change one
constraint live, and we ask why.

---

## Getting started

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python run.py            # http://localhost:5001
python -m pytest -q      # one test fails — that is Module A
```

Database: SQLite by default. Set `DATABASE_URL` to use Postgres
(`docker compose up -d` starts one).

---

## Submitting

1. Fork this repo (or create a branch if you have write access).
2. Commit your work with meaningful messages.
3. Open a pull request to `main` containing:
   - the modules you were assigned,
   - a **Tools used** section,
   - how to run and test your change,
   - decisions you made and anything you deliberately did not do.
4. Send us the PR link.
