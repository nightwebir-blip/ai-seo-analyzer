# AI SEO Analyzer

Compare candidate search queries against a saved HTML page, inspect heading and metadata issues, and optionally draft new metadata using a local language model.

## Run the example

Python 3.10+ with no third-party packages.

```bash
python3 analyze.py "inventory sync" "running shoes"
python3 -m doctest -v analyze.py
```

The demo page describes inventory updates. Its closest query is **inventory sync**, with a cosine similarity of **0.49904**. The second query scores zero. The audit also flags a missing meta description.

## Audit a page

Export a rendered page as UTF-8 HTML and pass two or more candidate phrases for comparison.

```bash
python3 analyze.py --html product.html "outdoor camera" "indoor camera"
python3 analyze.py --html product.html "دوربین مداربسته" "دستگاه ضبط"
```

The CLI prints JSON with the best match, all similarity scores, extracted title, H1 and description fields, and missing or duplicate field warnings. It returns a null match when no query shares any terms with the page.

## Optional local generation

With Ollama running locally, replace `MODEL_NAME` with an installed model.

```bash
python3 analyze.py --html product.html --model MODEL_NAME "outdoor camera"
```

The model receives the report, including query strings and extracted metadata, via the loopback interface. A failed request leaves the analysis intact. Review the draft against the actual product before publishing.

## Interpreting the score

The analyzer extracts text with Python's HTML parser, ignores script, style, template and noscript blocks, and fits smoothed TF-IDF weights to the page and supplied phrases. It then compares normalized vectors.

Similarity measures **word overlap**. It cannot determine intent from search results or predict ranking, CTR or conversion. Scores depend on the comparison set, so keep the queries fixed when comparing revisions. Navigation text may affect the result. The CLI does not execute JavaScript or fetch URLs.
