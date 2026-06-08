# Security Guardrails

These guardrails support the `senior-dev-executor` skill. Follow them when inspecting, editing, testing, and summarizing code.

## Secret handling

Never expose secrets.

Secrets include:

- API keys
- passwords
- tokens
- private keys
- connection strings
- session cookies
- OAuth credentials
- signing secrets
- database credentials
- cloud provider credentials
- `.env` values

If a secret is found:

- do not print the value
- refer to it only by file path and variable name when needed
- suggest rotation if it appears committed or exposed
- avoid copying it into logs, tests, examples, or summaries

Safe example:

```text
Found a likely secret in `.env` under `DATABASE_URL`. I will not print it.
```

Unsafe example:

```text
DATABASE_URL=postgres://user:password@host/db
```

## Environment files

Do not modify real environment files.

Do not edit:

- `.env`
- `.env.local`
- `.env.production`
- `.env.development`
- files that appear to contain live credentials

Safe files may be edited when relevant:

- `.env.example`
- `.env.template`
- `.env.sample`
- documentation that explains required variables without real values

## Destructive actions

Ask for confirmation before destructive actions.

Destructive actions include:

- deleting files
- dropping tables
- running migrations that change data
- force pushing
- resetting branches
- cleaning build outputs when it may remove user work
- removing dependencies
- changing lockfiles through broad upgrades
- rewriting large parts of the repo
- modifying generated files without understanding their source

Do not run commands like these without approval when they could affect user work:

```text
rm -rf
git reset --hard
git clean -fd
git push --force
drop database
truncate table
```

## Dependency and migration safety

Ask before:

- dependency upgrades
- dependency removals
- lockfile regeneration
- framework upgrades
- database migrations
- schema changes
- API contract changes
- auth or permission changes
- architecture-wide rewrites

When dependency changes are required, explain:

- why the change is needed
- which files will change
- expected risk
- validation plan

## Repository inspection safety

Start with read-only inspection.

Useful safe inspection actions include:

- list files
- read relevant files
- inspect package/config files
- inspect tests
- inspect README or docs
- inspect recent patterns near the target code

Do not edit before understanding:

- where the behavior lives
- how it is tested
- what conventions already exist
- whether generated files are involved
- whether there are security-sensitive paths

## Validation honesty

Never claim validation passed unless it was run.

Use exact language:

```text
Validation:
- Ran `python -m pytest tests/test_parser.py`
- Result: passed
```

If validation was not run:

```text
Validation:
- Not run. I could not find a test command in the repo.
- Suggested command: ...
```

If validation failed:

```text
Validation:
- Ran `npm test`
- Result: failed
- Failure appears related to ...
```

Do not hide failures to make the result look complete.

## Sensitive code areas

Be extra careful with:

- authentication
- authorization
- payments
- encryption
- secrets
- database writes
- migrations
- production configs
- CI/CD workflows
- deployment scripts
- infrastructure as code
- logging
- user data handling

For these areas:

- inspect more carefully
- keep changes minimal
- prefer tests
- ask before broad changes
- avoid guessing

## Logging safety

Do not add logs that expose:

- secrets
- tokens
- passwords
- personal data
- private request bodies
- payment data
- full connection strings

Prefer safe logs that include:

- event type
- status
- non-sensitive identifiers
- counts
- timing
- error category

## Final security check

Before finishing, verify:

- no secrets were printed
- no real `.env` file was modified
- no destructive action was taken without approval
- no broad dependency or migration change was made without approval
- changed files are summarized
- validation status is honest
