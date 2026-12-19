# Stage 2: Loading the orders database

Status: **done**, loaded manually in the Supabase SQL Editor, following Section 5 of the homework.

## What was done

1. Opened my own Supabase project (`tumiezjcwnhimwzrpvbu`) in the Supabase dashboard.
2. In **SQL Editor**, started a new query, pasted the whole of
   [`data/ferncastle_seed.sql`](../data/ferncastle_seed.sql) unchanged, and clicked **Run**.
3. The script's last statement returned the row counts. All four match the homework:

| Table (schema `ferncastle`) | Expected | Result |
|---|---:|---:|
| `customers`   | 15 | 15 |
| `products`    | 30 | 30 |
| `orders`      | 42 | 42 |
| `order_items` | 64 | 64 |

4. Checked row level security by hand in Supabase. All four tables returned `rowsecurity = true`:

| Table (schema `ferncastle`) | `rowsecurity` |
|---|---|
| `customers`   | true |
| `products`    | true |
| `orders`      | true |
| `order_items` | true |

The seed file in this repository is the original one, unchanged since the initial commit.

## Access notes

- Row level security is on for all four tables (checked above), and the seed adds no policies, so the public
  (anon or publishable) key can read nothing. The bot will read the tables with the secret key or
  the database connection string, which will be kept only in Colab Secrets, never in this repository.
- The tables are in their own schema, `ferncastle`. A direct Postgres connection reaches it as is;
  the Supabase API client would also need the schema exposed in the project's API settings.

## Why it was done manually

The first Stage 2 prompt ([`prompts/02-load-database.txt`](../prompts/02-load-database.txt)) asked
Claude Code to load the data through its Supabase connector. That connector turned out to be signed
in to another person's Supabase account, not mine. Claude Code only listed that account's projects,
found that the project it saw was paused, and stopped. It ran no SQL and changed nothing there.
I then asked how to connect my own account securely
([`prompts/02b-supabase-access.txt`](../prompts/02b-supabase-access.txt)), and in the end ran the
seed myself in the SQL Editor of my own project.

## Prompts for this stage

- [`prompts/02-load-database.txt`](../prompts/02-load-database.txt): the original Stage 2 request
- [`prompts/02b-supabase-access.txt`](../prompts/02b-supabase-access.txt): how to connect my own Supabase account
- [`prompts/02c-document-manual-load.txt`](../prompts/02c-document-manual-load.txt): documenting the manual load
- [`prompts/02d-document-rls-check.txt`](../prompts/02d-document-rls-check.txt): documenting the row level security check
