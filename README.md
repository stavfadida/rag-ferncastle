# Ferncastle Support Bot: RAG meets the orders database

A customer-care chatbot for Ferncastle Home, a fictional online furniture store. It answers
questions such as "Can I still return my sofa, and how much would I get back?" from two
sources, both read at question time:

- the **customer policy** (`Ferncastle_Home_Policy.pdf`), searched with RAG, and
- the **current customer's own orders**, read from a Supabase Postgres database.

Every answer that applies a policy rule cites its section, for example "(Section 5.1)".
Homework 8 of the AI Agents course.

| Notebook | What it does | Open |
|---|---|---|
| `1-index-ferncastle-policy.ipynb` | Splits the policy into chunks, embeds them and stores them in Supabase (run once) | <a href="https://colab.research.google.com/github/stavfadida/rag-ferncastle/blob/main/1-index-ferncastle-policy.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |
| `2-ferncastle-chatbot.ipynb` | The chatbot, its retrieval log, and the 15 official tests | <a href="https://colab.research.google.com/github/stavfadida/rag-ferncastle/blob/main/2-ferncastle-chatbot.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> |

Test results: **[tests.md](tests.md)**.

## How to run it from a fresh Colab session

1. **Load the orders database** (once). In your own Supabase project, open **SQL Editor**,
   paste the whole of [`data/ferncastle_seed.sql`](data/ferncastle_seed.sql) and run it. It
   creates the `ferncastle` schema with 15 customers, 30 products, 42 orders and 64 order items.
2. **Add two Colab Secrets** (key icon in the left sidebar) and turn on notebook access for each:
   - `OPENAI_API_KEY`: your OpenAI API key.
   - `SUPABASE_DB_URI`: the **Session pooler** connection string from the Supabase dashboard
     (**Connect**), with your database password in it. Colab cannot reach the IPv6-only
     "Direct connection" address.

   The notebooks read keys only from these secrets and never print them.
3. **Run `1-index-ferncastle-policy.ipynb`** (Runtime > Run all). It downloads the PDF from this
   repository and fills `ferncastle_rag.policy_chunks` (27 chunks). Run it again only if the
   policy changes; re-running replaces the chunks instead of duplicating them.
4. **Run `2-ferncastle-chatbot.ipynb`** (Runtime > Run all). The last two cells run the test
   interface (below).

## Design

### Model

| | |
|---|---|
| Chat model | `openai:gpt-6-luna`, a low-cost model, as in class. Set once, as `CHAT_MODEL` in the settings cell of notebook 2. |
| Embedding model | OpenAI `text-embedding-3-small` (1536 dimensions), the same in both notebooks |

### Chunking and the vector store (notebook 1)

- **Cleaning.** The running footer that `PyPDFLoader` extracts at the top of every page
  (`Page N of 7Ferncastle Home | Customer Policy | ...`) is removed, and so is the table of
  contents on page 1, which repeats the chapter headings.
- **One chunk per numbered section.** The text is split at the policy's own headings
  (`5.1 Return windows`, or `9. Ferncastle Club` for chapters without subsections). A line
  counts as a heading only if it has the next number in order. The result is 27 chunks: a cover
  chunk, the numbered sections 1.1 to 8.2, and chapters 9, 10 and 11. They are about 260 to 1,250
  characters long, about 490 on average.
- **Size and overlap.** A section longer than 1,500 characters would be split further with
  `RecursiveCharacterTextSplitter`, into pieces of 1,000 characters with an overlap of 150. No
  section of the current policy is that long, so no chunk overlaps another.
- **Metadata.** Each chunk keeps its `section` (for the citation), `section_title`, `chapter`,
  `chapter_title`, `page_start`, `page_end` and `source`. Its text starts with a header such as
  `Section 5.1 Return windows (chapter 5. Returns)`, which is embedded with it.
- **Vector store.** Supabase Postgres with **pgvector**, in a schema of its own,
  `ferncastle_rag`, separate from the orders in `ferncastle`. The table `policy_chunks` has
  `chunk_id` (primary key, from the section number), `content`, `metadata` (jsonb) and
  `embedding vector(1536)`. Row level security is on. The search function
  `match_policy_chunks` returns the nearest chunks by cosine similarity; with 27 rows, it is an
  exact search without an index. The notebook connects directly with `psycopg`, so no Supabase
  API key or exposed schema is needed. Re-indexing deletes and inserts all rows in one
  transaction.

### Retrieval settings (notebook 2)

- `search_policy(query, k)` embeds the query and returns the `k` closest chunks, each labelled
  with its section number and page.
- `k` is **6 by default** (`TOP_K`) and **at most 12** (`MAX_TOP_K`): the model may ask for more
  when a first search is not clear, and the code caps it.
- The model is told to write concise, policy-style queries that include the facts of the order
  (category, made to order, clearance, status, Club membership...), to search once per topic,
  and to search again with broader wording and a larger `k` before concluding that the policy
  has no answer.

### Agent architecture and fixed context

One tool-calling agent in a small LangGraph graph, the same shape as in class: the `chatbot`
node calls the model, `ToolNode` runs the tools it asks for, and the graph returns to `chatbot`
until the model answers. `InMemorySaver` keeps each conversation's messages.

| Tool | Purpose |
|---|---|
| `get_my_orders` | The current customer's account, orders and order items |
| `search_policy` | Policy chunks from the vector store |
| `calculate` | Money arithmetic |
| `add_days`, `days_between` | Date arithmetic |

The system prompt holds the fixed date, how to work and what a complete answer contains, and
the safety rules. It holds no fee, period or other policy rule. The only policy text in it is
the **fixed context: Sections 1.2 (definitions) and 1.3 (how days are counted)**. These are read
at start-up from `ferncastle_rag.policy_chunks`, because almost every answer needs them and a
search does not always return them. Every other rule comes from retrieval.

### Order facts, read-only access

- `get_my_orders` runs three fixed, parameterized queries at question time: the customer
  (`customers`), their orders (`orders`, newest first), and their order items (`order_items`:
  quantity, price paid, clearance, assembly fee) joined with `products` (name, category, made to
  order, list price, today's price).
- All database access goes through `read_only_queries`, which runs the queries in a **READ ONLY
  transaction**: Postgres rejects any write. A cell in notebook 2 checks this with an `UPDATE`
  that matches no row, which Postgres refuses.
- The model never writes SQL. No tool runs arbitrary SQL or writes to the database.
- Customer notes on orders are passed to the model wrapped with a warning that they are data,
  not instructions, and the system prompt says they cannot change the policy.

### The current customer and customer isolation

- The application chooses the customer: `start_conversation(customer_id)` checks the customer
  exists and records it for a new conversation ID.
- `ask(conversation_id, message)` passes that customer ID to the tools in the run's
  configuration (`config["configurable"]["customer_id"]`). LangChain gives the configuration to
  the tool directly; the model never sees it and cannot change it.
- `get_my_orders` has **no parameters** the model can fill, and every query filters on that
  customer ID. Another customer's order is never read, so the bot cannot reveal it or confirm
  that it exists; it says only that it cannot find the order among the customer's orders.

### Calculations and the fixed date

- **Money** is computed by `calculate`, which parses the expression with Python's `ast` module
  and evaluates only numbers, `+ - * /` and parentheses with `Decimal`, rounded to cents (half
  up). Nothing goes to `eval`.
- **Dates** are computed by `add_days` and `days_between` (calendar days, with weekdays).
- The model reads the rules from the retrieved policy text and must use these tools for every
  amount, date and weekday; no business rule is in the code.
- **Today is fixed** as `TODAY = date(2027, 2, 15)` (Monday, February 15, 2027) in the settings
  cell of notebook 2, and is used for every calculation.

### Test interface

Notebook 2 has two test cells:

- **Section 6, "Test the bot"**: set `CUSTOMER_ID` and `MESSAGE`, then run the cell. It starts a
  fresh conversation for that customer and prints the answer and the **retrieval log**:
  - every policy search, with its query and the chunks returned (chunk ID, section, page,
    similarity);
  - every database read, with the customer's rows from each table;
  - every calculation, with its result.
- **Section 7, "Run the official tests"**: runs T1 to T15 with the exact customer IDs and
  messages from the homework, each in a new conversation. For T12 it also prints the full chunk
  text and every database column, for the submission screenshots. Answers are not scored
  automatically.

The results, with every answer, are in [tests.md](tests.md).

## Repository contents

| Path | Contents |
|---|---|
| `1-index-ferncastle-policy.ipynb`, `2-ferncastle-chatbot.ipynb` | The two notebooks |
| `Ferncastle_Home_Policy.pdf`, `data/` | The provided policy and orders data, unchanged |
| `tests.md` | Results of the 15 official tests, and the history of earlier runs and fixes |
| `prompts/` | The prompts given to the AI coding assistant at each stage, verbatim |
| `docs/02-database-setup.md` | How the orders database was loaded and checked |
