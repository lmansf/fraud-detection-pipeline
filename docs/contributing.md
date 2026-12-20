# Contributing

> The project is retired (Oct 14 to Nov 23, 2026); these notes are kept for anyone running the generator again.

## Environment setup

Python 3 and `pip install psycopg2-binary` (in a virtual environment if you like). `--dry-run` needs no database.

## Working with notebooks

- Clear cell outputs before committing so diffs stay small and generated data stays out of git.
- Set random seeds explicitly so results can be reproduced.

## Generated data

Generated orders live in the Supabase raw tables, not in git. Only the seed CSVs under `data/seed/` are committed.

## Documentation

When you add or change a pipeline stage, update the matching page under `docs/` and the roadmap in the `README.md`.
