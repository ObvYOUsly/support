# 📖 ObvYOUsly Documentation

Pick your product to get started:

- [ProERD](proerd/)
- [Ivory Postgres](ivorypostgres/)
- [Ivory CLI Postgres](ivoryclipostgres/)
- [OctavoSQL](octavosql/)
- [OctavoSQL CLI](octavosqlcli/)

Docs are growing all the time. Can't find what you need? Ask in `#support` on [Discord](https://discord.gg/2sfttxaKPk).

## Writing docs (for staff)

Each product folder uses the same subfolders: `getting-started`, `how-to`, `reference`, `troubleshooting` and `licensing`.

- One topic per page, with a clear H1 and short H2 sections.
- Front matter on every page:

  ```yaml
  ---
  product: ProERD
  applies_to: "2026.12+"
  tier: Free        # Free, Pro or Corp
  last_reviewed: 2026-12-14
  ---
  ```

- Write troubleshooting pages as **symptom → cause → fix**.
- Nothing secret: no internal runbooks, key-signing details, or Corp pricing.
