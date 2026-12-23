<div align="center">

<img src="assets/banner.png" alt="The model is the easy part. Proving the answer is right is the hard one." width="100%">

# Yash Raj Pandey

**AI systems engineer at UF/IFAS**

I work on the layer where AI systems quietly go wrong, and I prove it.

<a href="https://yashrajpandey.com"><img src="assets/work-link.svg" alt="Portfolio" height="38"></a>
&nbsp;&nbsp;
<a href="https://yashrajpandey.com/writing/"><img src="assets/writing-link.svg" alt="Writing" height="38"></a>
&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/yashrajpandeyy/"><img src="assets/linkedin-link.svg" alt="LinkedIn" height="38"></a>
&nbsp;&nbsp;
<a href="https://x.com/devYRPauli"><img src="assets/x-link.svg" alt="X" height="38"></a>
&nbsp;&nbsp;
<a href="https://yashrajpandey.com/Resume_YashRaj.pdf"><img src="assets/resume-link.svg" alt="Resume" height="38"></a>

</div>

Most of my side projects start with a bug I could not leave alone.

## What I work on

At UF/IFAS I build and run AI systems for scientific research. One constraint
shapes everything else: research data stays on infrastructure the university
controls.

The model is the easy part. You download it and it answers. The hard part is
working out what the question was before any model runs, getting clean text out
of documents that resist it, and proving an answer is right before a scientist
acts on it. A confident wrong number is worse than an error.

Some of what that has meant:

- About twenty routing rules, each correct on its own, collided in production. I
  replaced them with one deterministic arbiter that can be read and tested.
- A hand-written agent loop grew until one tool failure could stop the whole
  assistant. I replaced it with a proven framework, and shipped it only after it
  beat the old one on a held-out set.
- Every number in an answer traces back to the tool result it came from.
- An alarming document-quality metric turned out to be a measurement bug, not
  damaged text. Check the alarm before you act on it.

I also lead a data platform for agricultural research. It brings scattered
spreadsheets into one system of record: about 1.5 million research records, used
by more than 30 researchers across five labs.

I joined UF/IFAS in March 2025 after my MS at the University of Florida. Two
promotions since. I am now the AI Agents Architect.

## Projects

| Project | What it does |
|---|---|
| [Podium](https://github.com/devYRPauli/podium) | Runs delegated coding work with acceptance checks and durable receipts. |
| [Baton](https://github.com/devYRPauli/baton) | The earlier delegation system that led to Podium, with durable jobs, focused briefs, and independent verification. |
| [Looma](https://github.com/devYRPauli/looma) | Turns coding-agent history into resumable project context. Local-first, zero dependencies, and available on PyPI. |
| [willitcall](https://github.com/devYRPauli/willitcall) | Tests tool calling across local models, quantizations, templates, and inference servers. |
| [Putaway](https://github.com/devYRPauli/putaway) | A Mac menu bar app that files Downloads into the folders you already have. It shows the plan first, and Undo puts everything back. |
| [mddocs](https://github.com/devYRPauli/mddocs) | Adds real-time collaboration, comments, suggestions, and an agent API to Markdown files stored in git. |
| [TabFM evaluation](https://github.com/devYRPauli/tabfm-evaluation) | Reproduces Google's TabFM across three machines and 13 datasets, including baselines, failure analysis, and upstream fixes. |
| [TurboQuant evaluation](https://github.com/devYRPauli/turboquant-m1pro-evaluation) | Tests KV-cache compression on a 16 GB M1 Pro across MLX and llama.cpp. |
| [Crowd](https://devyrpauli.github.io/crowd/) | A browser simulator. Draw a venue in 3D, say who comes, and watch how people move through it. |
| [Portfolio](https://github.com/devYRPauli/portfolio) | The text-first Astro site for my work, writing, and project notes. |
| [World Cup 2026 Picks](https://github.com/devYRPauli/world-cup-2026-picks) | A self-hosted prediction pool with live scoring, group picks, knockout picks, and final results. |
| [Football Hub](https://github.com/devYRPauli/football-hub) | A live football dashboard for standings, fixtures, and top scorers across seven competitions. |
| [ApplyScore](https://yashrajpandey.com/work/applyscore/) | A Chrome extension for comparing a resume with a job posting. |

## Open source

**167 merged pull requests across 42 external projects.** Almost none of them are
features. Most are the class of bug that returns a plausible wrong answer
instead of an error.

| Project | Stars | Merged | What I work on there |
|---|---|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 140k | 7 | Kernels. Wrong gradients under in-place aliasing. A routing table that must not be quantized. A CUDA copy that corrupted strided destinations. A quantizer scale search that rounded invalid values. A chat parser that ignored the JSON schema. |
| [RAGFlow](https://github.com/infiniflow/ragflow/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 95k | 37 | Document parsers. Dropped table cells, spliced CSV fields, crashes on valid input. |
| [Docling](https://github.com/docling-project/docling/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 72k | 3 | Office document conversion. A reply in a threaded Excel comment that overwrote the first message. ODT comments spliced into the text they annotated. Image file paths written into the text of an ODT list item. |
| [Mem0](https://github.com/mem0ai/mem0/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 70k | 4 | Retrieval and vector store correctness. |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 69k | 2 | Prompt compression and token counting. A compressed prompt that dropped the image attached to the current message. A token count that ignored the text of a message with an attachment. |
| [LiteLLM](https://github.com/BerriAI/litellm/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 65k | 3 | Billing. People pay these numbers. |
| [Agno](https://github.com/agno-agi/agno/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 43k | 7 | A reader that took the user id from the wrong field. Chunking that emitted a duplicate trailing chunk. A PPTX reader that skipped the text inside grouped shapes, and the same bug plus lost line breaks in the Google Drive reader. MongoDB session and memory searches that read user text as a regex. A YouTube tool that found no video ID in Shorts, live and mobile URLs. A calendar tool that failed on a one-day window and skipped the last day's events. |
| [Crush](https://github.com/charmbracelet/crush/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 29k | 4 | Model cost tables. Cache-create and cache-hit prices read from each other's keys. An enricher that overwrote a capability the user had already set. A provider cache that ignored the data-directory override. Session and stats commands that opened an empty database when run from a project subdirectory. |
| [MLX](https://github.com/ml-explore/mlx/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 29k | 4 | Undefined behavior in shape arithmetic. Wrong complex gradients. |
| [MLflow](https://github.com/mlflow/mlflow/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 29k | 1 | Server extension points. An entry point that lets a plugin supply the job store, so the job runner and job cleanup work on a backend the built-in store does not serve. |
| [CodexBar](https://github.com/steipete/CodexBar/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 23k | 11 | Pricing tables, quota display, reset-date rollover, cache-token accounting. |
| [PEFT](https://github.com/huggingface/peft/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 22k | 1 | Adapter targeting. A fine-tuning method that wrapped no layers and raised no error, so the documented example trained 0 parameters. |
| [txtai](https://github.com/neuml/txtai/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 13k | 5 | Embeddings and retrieval correctness. |
| [Knip](https://github.com/webpro-nl/knip/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 12k | 9 | A CLI flag that parsed to NaN, which switched the CI exit-code gate off in silence. A suppression tag that stopped applying to members. An unused tag on an enum or namespace member that was never reported. An excluded tag that had no effect on an entry re-export. Tags read under the wrong name when an entry renamed a re-export. Four plugins that missed a config file or a plugin name: Jest, Commitlint, simple-git-hooks and Capacitor. |
| [LanceDB](https://github.com/lancedb/lancedb/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 12k | 3 | Rerankers and embeddings. A reranker that put each relevance score on a different row. Rerankers that ignored an explicit API key when an environment key was set. An embedding class that sent the first instance's API key from every later instance. |
| [pypdf](https://github.com/py-pdf/pypdf/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 10k | 1 | PDF parsing, which sits under most ingestion pipelines. |
| [SQLFluff](https://github.com/sqlfluff/sqlfluff/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged) | 10k | 14 | SQL linting and templating. A line-length check that skipped unrendered Jinja source. A line-length fix that moved a comment holding a template tag. Token text lost before a Jinja tag. A rule that crashed on an all-underscore identifier. An ignore file that did not apply below its own directory. Parser gaps in BigQuery, Postgres, Databricks and DuckDB. |

The other 51 are spread across 25 smaller projects: mlx-lm,
turboquant_plus, and a long run through Peter Steinberger's tool ecosystem.
Three are in [google-research/tabfm](https://github.com/google-research/tabfm/pulls?q=is%3Apr+author%3AdevYRPauli+is%3Amerged),
Google's tabular foundation model: prediction that crashed on multi-device
hosts, float targets that crashed on Apple Silicon, and a categorical encoder
that ignored its own missing-value setting. I found the first one during my own
evaluation of the model, which is the short version of how most of these start.

Another 42 pull requests are open. When I cannot fix something myself I file the
reproduction instead, which is where my 16 upstream issues come from.

[See every external merged pull request](https://github.com/search?q=is%3Apr+author%3AdevYRPauli+is%3Amerged+-user%3AdevYRPauli+-user%3Avikumkbv+-user%3Aomonimus1+-user%3AC0D1NG+-user%3Aankit039+-user%3AJetBrains&type=pullrequests).

## Writing

- [The Work You Don't Do: Losing Two Optimization Competitions the Same Way](https://yashrajpandey.com/writing/the-work-you-dont-do/)
- [Eight Submissions, Zero Promotions: A Week Inside mlx.fast on the Wrong Hardware](https://yashrajpandey.com/writing/eight-submissions-zero-promotions/)
- [I Tried to Break Google's New Tabular Foundation Model. Then I Fixed It.](https://yashrajpandey.com/writing/breaking-google-tabfm/)
- [Same Weights, Same Prompt, Opposite Results - Why Local Tool Calling Breaks](https://yashrajpandey.com/writing/same-weights-opposite-results/)

I mostly work in Python, TypeScript, Rust, SQL, C, C++, and Bash. Outside work,
I follow football, play tactical shooters and story-rich RPGs, and listen to
lo-fi while I build.
