### Step 1
```
Read these papers and create entity pages in wiki/. For each key concept
create a markdown file with a summary, explanation, related links using
[[brackets]], and note any contradictions between papers.
```
```
Read the files under the folder raw and create entity pages in wiki folder. For each key concept
create a markdown file with a summary, explanation, related links using, also create an index.md listing every entity page with a one-line description, and a log.md tracking what was compiled and when
[[brackets]].
```
### Step 2
Drop a new paper into raw/, any paper related to transformers, language models, or AI alignment works well. Then run the compilation prompt again, this time with a small addition:
```
A new source has been added. Read it alongside the existing wiki pages.
Update any existing entity pages affected by this new source.
Create new entity pages for any new concepts introduced.
Flag any contradictions with previously compiled knowledge.
```
This is where the compound effect becomes visible. The new paper does not just create new pages, it enriches the pages already there. A page on “attention mechanism” that had two outgoing links might now have five. A claim that went unchallenged might now have a contradiction flagged.

### Step 3
Every time your wiki reaches roughly 20 new pages, run this maintenance prompt:
```
Audit the entire wiki/ folder. Identify: 1. Orphan pages — pages that no other page links to 2. Missing pages — concepts referenced with [[brackets]] that dont have their own page yet 3. Contradictions — claims that conflict across pages 4. Stale claims — things that may have been superseded by a more recent source in raw/ Suggest fixes and, where confident, apply them directly.
```

This is the self-healing step. It is what keeps the wiki accurate as it grows, rather than slowly drifting into quiet inconsistency.

Tip: “Run linting after every 20 new pages, or any time you add a source that significantly updates a topic already in the wiki.”

After this step you should have: A clean, internally consistent wiki with no orphan pages and all flagged contradictions resolved or noted.
