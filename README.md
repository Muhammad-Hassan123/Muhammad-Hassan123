# Muhammad Hassan

AI engineer. I build LLM applications (RAG, structured outputs, evaluation and guardrails) and the backend and data work they run on, mostly in Python, FastAPI and Postgres.

My work code is private (client work). This account has my personal projects and open-source fixes.

### Projects

- [fbr-pos-invoicing](https://github.com/Muhammad-Hassan123/fbr-pos-invoicing): point of sale with tax-authority digital invoicing. ASP.NET Core Web API, EF Core, SQL Server, React.
- [mini-c-parser-rust](https://github.com/Muhammad-Hassan123/mini-c-parser-rust): front end for a small C-like language: three lexers compared side by side, a recursive-descent parser and JSON AST output. Rust.
- [Data-Structures-cpp](https://github.com/Muhammad-Hassan123/Data-Structures-cpp): AVL tree, hash map and set, heap, trie, graph and more, written from scratch. C++.

### Open source

- **qdrant/qdrant-client** [#1740](https://github.com/qdrant/qdrant-client/pull/1740): stops local mode from putting two collections in one storage folder on case-insensitive file systems, where their points were silently mixed. In review.
- **milvus-io/pymilvus** [#3977](https://github.com/milvus-io/pymilvus/pull/3977): fixes a unit test that failed at random on Windows CI. On Python before 3.13, Windows `time.monotonic()` only ticks every 15.6 ms, so a 10 ms sleep could read as no time passed. In review.
- **docling-project/docling** [#5777](https://github.com/docling-project/docling/pull/5777): in the new MediaWiki backend, text after an image or infobox on the same line became a code block, because its leading space looked like the wikitext indent for preformatted text. In review.
- **aurelio-labs/semantic-router** [#889](https://github.com/aurelio-labs/semantic-router/pull/889): sync router calls hung forever in a forked process (`gunicorn --preload`, celery prefork), because the forked child inherited the shared event loop but not the thread running it. The fix drops the inherited loop in the child. In review.

### Links

[Portfolio](https://muhammad-hassan123.github.io) · [LinkedIn](https://www.linkedin.com/in/muhammad-hassan-929312338) · mhassan.workmail@gmail.com
