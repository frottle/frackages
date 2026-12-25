# frackages

Frottle packages (`frackages`). Everything here is written in Frottle and
licensed AGPL-3.0-or-later unless noted. Packages are built and installed on
device with [`frmanager`](https://github.com/frottle/frmanager).

Every package is linted by `frinter`, the radical Frottle linter, which is
itself the first package here.

## Packages

Base packages:

- `linter` - `frinter`, the radical Frottle linter
- `collections` - list algorithms (sorting, chunks, zipWith, flatMap)
- `strings` - string helpers (trim, split, join, replace)
- `math` - number theory and float helpers
- `json` - JSON parser and serializer
- `diffmem` - diff-memory state helpers built on Frottle spaces

Python-inspired top packages rewritten in Frottle:

- `requests` - HTTP client over Frottle TCP builtins
- `numpy` - numeric vectors, matrices, dot products
- `pandas` - column-oriented data frames
- `pytest` - tiny test runner with diff-memory results
- `flask` - micro web framework over Frottle TCP builtins
- `click` - command-line argument parsing
- `rich` - terminal tables, bars, panels, rules
- `pydantic` - schema validation
- `beautifulsoup4` - simple HTML tag/attribute/text extraction
- `tqdm` - progress bars and timing

Container tooling:

- `podman` - native Frottle Podman-style OCI engine: Docker/OCI reference parsing, registry v2 `pull` with Bearer token auth, content-addressed image store, container lifecycle (`create`/`run`/`start`/`stop`/`rm`/`inspect`), tags, JSON state, and OCI image layout `load`/`save`
- `maps` - persistent maps built from association lists
- `ml` - machine learning kernels in pure Frottle on `Array<Float>`: matmul,
  matvec, softmax, GELU, LayerNorm, MSE/cross-entropy, linear regression
  training
- `surf` - minimal Frottle web browser inspired by suckless surf; imports
  `requests` and `beautifulsoup4` to fetch and render pages
- `wasm` - Frottle to WebAssembly compiler emitting a real `.wasm` binary with
  an exported `compute() -> i32` for integer expressions
- `postgres` - PostgreSQL 18 wire-protocol server in Frottle (startup/SSL negotiation, simple and extended query protocol, RowDescription/DataRow/ErrorResponse/ReadyForQuery, SQL lexer/executor for CREATE/DROP/INSERT/SELECT/UPDATE/DELETE/WHERE AND/OR/NOT/ORDER BY/LIMIT/OFFSET/SET/SHOW/transactions, JSON catalog persistence via `POSTGRES_DATA`) plus the relational helper API with JSON persistence and diff-memory state
- `csv` - RFC 4180 CSV parser/serializer with quoted fields, escaped quotes, embedded newlines, and CRLF support
- `statistics` - mean, median, variance, stddev, percentile, mode
- `regex` - tiny regex engine with literals, `.`, `*`, `+`, `?`, `^`, `$`
- `diffbank` - ledger where deposits/transfers patch only changed fields via
  Frottle's diff memory; includes stats/compaction/demo
- `diffkv` - versioned document store showing diff updates, compaction, and
  diff-memory stats
- `datetime` - leap years, days-in-month, weekday, date/time formatting,
  unix timestamps, UTC conversion and ISO formatting
- `random` - deterministic PRNG (ints, floats, bools, choices, shuffle)
- `logging` - leveled logger with prefixes and key=value fields
- `sets` - persistent set operations (union, intersection, difference, subset)
- `toml` - TOML subset parser/renderer (strings, ints, bools, arrays, sections)
- `frfmt` - Frottle source formatter (tabs, trailing whitespace, blank lines)
- `yaml` - flat YAML subset parser/renderer (strings, ints, bools, lists)
- `bits` - bitwise AND/OR/XOR/NOT, shifts, popcount, power-of-two
- `path` - basename, dirname, extension, stem, join/split paths
- `hash` - FNV-1a/djb2 string hashing and hex rendering
- `semver` - semantic version parsing, comparison, constraints, bumping
- `url` - URL decomposition, query parsing/building, percent-encoding/decoding
- `base64` - RFC 4648 base64 encoding and decoding with whitespace-tolerant decode
- `graph` - persistent directed graph with BFS, DFS, shortest path, reachability, and topological sort/cycle detection
- `site` - full-stack Frottle Notes app: HTML UI, tag cloud/filtering, JSON CRUD/tags/export/import API with pagination on `flask` + `postgres`
- `heap` - persistent skew heap priority queue with push, peek, pop, and sorted drain
- `deque` - persistent double-ended queue with amortized O(1) operations at both ends
- `itertools` - iterator-style list combinators: enumerate, zip, chain, flatten, cycle, repeat, take/drop while, slice, product, combinations, permutations, groupBy, pairwise, accumulate, range
- `glob` - fnmatch-style wildcard matching (`*`, `?`, `[abc]`, `[a-z]`, `[!...]`) with filtering and magic detection
- `configparser` - INI-style configuration parser/renderer with sections, typed getters, set/remove, and round-trip rendering
- `decimal` - fixed-point decimal arithmetic with parsing/rendering, add/sub/mul/div, rounding, normalization, and comparisons
- `uuid` - UUID validation/parsing/formatting and deterministic or time-seeded v4 generation
- `functools` - function combinators (pipe/compose/on/negate/applyN/fixedPoint) and diff-memory memoization cache
- `bisect` - binary search (`left`/`right`), membership, range counts, sorted insertion/removal
- `struct` - binary integer packing/unpacking for u8/u16/u32/i16/i32 in big and little endian
- `html` - HTML escaping, named/decimal/hex entity decoding, tag stripping, and text extraction
- `shutil` - filesystem helpers: exists/mkdir/copy/move/remove/list/read/write and file size
- `tempfile` - temporary file/directory creation, custom temp roots, and cleanup helpers
- `shlex` - POSIX shell-style quoting, splitting, and joining of argument lists
- `textwrap` - word wrap/fill, indentation, dedenting, and shortening helpers
- `secrets` - random token bytes/hex/base64url generation, bounded randoms, choices, constant-time compare
- `operator` - first-class operator functions for arithmetic, comparisons, booleans, strings, and lists
- `fractions` - exact rational arithmetic with parsing, normalization, comparisons, and conversion
- `xml` - lightweight XML escaping/unescaping, attribute parsing, tag lookup, and element rendering
- `argparse` - declarative CLI option/flag/positional parsing with defaults and validation errors
- `email` - email validation, normalization, splitting, redaction, and address-list parsing
- `calendar` - month names/abbreviations, weekdays, leap years, month days, quarters, and Monday-first month grids
- `colorsys` - RGB/HLS/HSV/YIQ color-space conversions and hex color helpers
- `http` - HTTP status text/class helpers and case-insensitive header parsing/rendering
- `enum` - named integer enumerations with label/value lookup, case-insensitive parsing, and introspection
- `queue` - persistent FIFO queues with rotation and LIFO stacks built on `deque`
- `ipaddress` - IPv4 parsing/formatting, integer conversion, private/loopback checks, CIDR, networks, masks, and broadcasts
- `binascii` - hex encoding/decoding, CRC-32, and Adler-32 checksums for ASCII strings
- `hashlib` - SHA-256 digest bytes, binary digests, and hex digests for ASCII strings and byte lists
- `hmac` - HMAC-SHA256 over byte lists and strings, hex digests, and constant-time comparison
- `codecs` - UTF-8 encoding/decoding, UTF-8 byte lengths, and ROT13 text transforms
- `difflib` - longest common subsequence, similarity ratios, line diff operations, and unified diffs
- `froshdb` - memory-mapped fixed-record binary table reader with big-endian integer fields and UTF-8 string blobs
- `normalize` - legacy Polish mojibake repair, cp1250 mapping, display cleanup/artifact stripping, diacritic folding, search text/tokens, sanitization, and safe-token checks
- `inventory` - exam paper id parsing, subject/category/year/month/level/variant extraction, and directory kind/sequence classification
- `answers` - answer-key letter extraction (single, numbered, compact T/F, choice lists, combos, `lub` alternatives) and parent/Z-number lookup fallback
- `jev` - Jev typed answer flattening, capability vectors, stable grouping, and topic criteria
- `sections` - task marker detection (Zadanie/Temat/Task/przykładowe/bare/Arkusz), points parsing, and page/line section slicing with ruled-space cropping
- `matching` - Meilisearch-style typo tolerance tiers and frequency-based relaxed attempt ordering
- `query_syntax` - SearXNG-style bang, quoted phrase, exclusion, lucky, and bang suggestion parsing
- `rerank` - explainable local reranker with base/coverage/anchor/meta/phrase/length/quality/excerpt feature contributions
- `similar` - TF-IDF cosine question similarity with unigram/bigram vectors, paper-copy filtering, and greedy diversity
- `markdown` - safe minimal Markdown renderer with headings, emphasis, code fences, lists, tables, blockquotes, local images, safe links, and math blocks
- `gen` - seeded arkusz assembly with difficulty ramp, topic diversity, per-paper cap, subpoint attachment, finalization, and answer lines
- `source_policy` - public/full source visibility, link labels, and hidden mirrored-image path policy
- `highlight` - Elasticsearch-style highlighted fragments around prefix matches with HTML escaping and middle cropping
- `ocr` - OCR text-layer checks for control-character garbage, shifted-font decoding, and noise-only pages
- `analytics` - coarse section bucketing, bot detection, and pure in-memory usage counters
- `vocational` - vocational qualification symbols/codes, trade taxonomy matching, category lookup, and glued code expansion
- `informator_topics` - official matura topic fallback labels, informator heading extraction, cleanup, and merge rules
- `topics_engine` - content-based matura topic classifier with curated keyword rules, TF-IDF vocab mining, and centroid confidence gating
- `nlq` - Polish natural-language query instructions, subject hints, token stemming, domain-anchor checks, and synonym expansions
- `math_topics` - statistics sub-topic detection and probability-label refinement for mathematics tasks
- `metatags` - hidden deterministic command/representation tags and Jev bloom/time/tool labels
- `ai_format` - tidy AI solver solutions: pipeline-note cleanup, bold section labels, price escaping, and plain-text maths to TeX
- `taxonomy` - hierarchical ltree taxonomy path generation, subject topic mappings, and Polish slug labels
- `sitemap` - static sitemap XML serialization with image entries, static pages, and sitemap indexes
- `dedup` - duplicate paper detection from shared normalized question-text hashes with containment, variant, and vocational-bank guards
- `front` - front-proxy rate-limit rules, no-cache prefixes, endpoints, and response constants
- `solutions` - per-paper JSON storage for AI-generated solutions, atomic save, solved/unsolvable entries, and paper ID listing
- `assets` - CSS/JS asset minification, media types, file listing, and strong ETags
- `clef` - Clef 2 CoralBricks API key/env resolution, Jev payload building, HTTP posting, and tag parsing
- `config` - shared corpus paths, public site constants, typo/OCR tuning defaults, and env overrides
- `aggs` - Elasticsearch-style aggregation validation, SQL condition building, and in-memory terms/stats/histogram/range/percentile/filter buckets
- `biologhelp_import` - link corpus questions and subpoints to biologhelp.pl task pages without copying content
- `cloudflare` - Cloudflare analytics token resolution, fallback hourly traffic data, count formatting, and GraphQL stats parsing
- `sprawnamatura_import` - source-label metadata, answer entry construction, and text-similarity leftover matching for sprawnamatura tasks
- `szybkiekorepetycje_import` - task number parsing, whitespace cleanup, description/pseudocode text assembly, and enrichment entry construction
- `maturaonline_import` - arkusz slug parsing and matching, MDX/HTML solution flattening, short-answer extraction, and enrichment entry construction
- `matematykaorg_import` - arkusz slug-to-paper mapping, answer letter routing, paper metadata/categories, and task URLs
- `pytania_import` - pytania-maturalne subject/level/year/month resolution, topic extraction, ambiguity handling, and enrichment mapping
- `pytania_scrape` - facet query payload enumeration, result decoding, canonical hit IDs, and topic-merging task aggregation
- `maturazai_scrape` - math/open question normalization, CKE answer extraction, Polish question flattening, and embedded arkusze code parsing
- `maturazai_import` - maturazai metadata normalization, content-verified paper matching with ambiguity rejection, subpoint aggregation, and pseudo-paper construction
- `zadaniazmatur_import` - zadaniazmatur HTML/LaTeX cleaning, site id parsing, answer routing, subject/level resolution, and paper index matching
- `skul_import` - skul.pl textbook exercise grouping, topic deduplication, rich answer routing, source references, and stale-row hiding

## Install

```sh
frottle run frmanager.fr install-package linter
frottle run frmanager.fr install-package requests
```

All packages are original Frottle implementations inspired by the named
permissively licensed projects; no upstream code is copied. See `NOTICE`.
