# Which Sources Do ChatGPT, Claude, Gemini, and Perplexity Cite for B2B Consultancies? (2026 Benchmark)

**Report ID:** TVL-2026-12
**Publisher:** [Tevelis Research](https://tevelis.com/) (Tevelis Limited, Cyprus)
**Author:** [Amos Weiskopf](https://tevelis.com/amos/)
**Interactive Explorer and Full Report:** [https://tevelis.com/research/ai-b2b-citations/](https://tevelis.com/research/ai-b2b-citations/)
**Zenodo DOI:** [10.5281/zenodo.24877545](https://doi.org/10.5281/zenodo.24877545)
**License:** CC-BY-4.0

## Summary

On December 6, 2026, Tevelis ran 40 unbranded high-intent B2B buying prompts across 8 consultancy verticals through live web-grounded search on ChatGPT, Claude, Gemini, and Perplexity (160 completed runs, 1,150 raw URL citations, 861 prompt-engine domain appearances, 595 unique domains).

## Key Findings

- **Roundup listicles dominate Claude and Perplexity:** 69.2% of Claude citations (249/360) and 63.5% of Perplexity citations (254/400) come from roundup listicles ("best", "top", "ranking", "alternatives"), compared with 35.3% on ChatGPT (94/266).
- **80.8% of cited domains appear in only 1 engine:** 481 of 595 unique domains were cited by a single assistant. Only 5 domains (0.8%) appeared across all 4 engines (`cascadeinsights.com`, `directiveconsulting.com`, `gtmbrain.com`, `breakingb2b.com`, `seocom.agency`).
- **Pairwise domain overlap stays at or below 18%:** Jaccard similarity ranges from 4.0% (Claude vs. Gemini) to 18.0% (Claude vs. Perplexity).
- **First-party vendor/agency sites outweigh directories and forums:** Consultancy & Vendor Sites represent 89.7% of domain citations, B2B Directories & Reviews 4.3%, Editorial & Trade Media 3.7%, Community & UGC 1.6%, and Reference & Official 0.7%.
- **Web grounding gap:** Perplexity cited web sources on 40/40 prompts (100%), ChatGPT 38/40 (95%), Claude 37/40 (92.5%), and Gemini 11/40 (27.5%).

## Files

- `data/all_citations.csv`: All 1,150 raw URL citations with prompt, vertical, engine, domain, source type, and title.
- `data/top_domains.csv`: All 595 cited domains ranked by prompt-engine appearances and engine coverage.
- `data/summary_by_engine.csv`: Per-engine citation volume and source mix breakdown.
- `data/source_type_by_category.csv`: Source type share across all 8 B2B verticals.
- `data/engine_overlap.csv`: Pairwise shared domains and Jaccard similarity matrix.
- `charts/`: Publication-ready PNG charts under CC-BY-4.0.

## Citation

```bibtex
@dataset{tevelis2026aib2bcitations,
  title       = {Which Sources Do ChatGPT, Claude, Gemini, and Perplexity Cite When B2B Buyers Search for Consultancies?},
  author      = {Weiskopf, Amos},
  institution = {Tevelis Research},
  number      = {TVL-2026-12},
  year        = {2026},
  month       = {dec},
  url         = {https://tevelis.com/research/ai-b2b-citations/}
}
```
