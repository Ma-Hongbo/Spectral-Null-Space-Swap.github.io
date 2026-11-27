# S³: Spectral Null-Space Swap — Project Website

Companion academic webpage for **S³: Spectral Null-Space Swap Makes Reasoning Models Efficient** (`arXiv:2609.37976`), styled after [ESI-Bench.github.io](https://github.com/ESI-Bench/ESI-Bench.github.io).

## Structure
- `index.html`: Main project page featuring:
  1. Publication Hero Header (`arXiv:2609.37976`, Authors, 4 University Emblem Medallions)
  2. Centerpiece **5-Minute Concise Explainer Video** (`static/videos/s3_concise.mp4`) with interactive timestamp pills
  3. Key Metrics, Abstract & 3-Column TL;DR Cards
  4. **Chapters 1–4 Deep-Dive Sections**, each combining mathematical formulations, 300-DPI paper figures & benchmark tables, and its full-length Chapter Video (`c1`–`c4`)
  5. Interactive Modality Pareto Tabs, Multimodal Case Studies, and One-Click BibTeX Citation
- `static/videos/`: Self-contained `1080p` MP4 videos (`14–20 MB` each, all well under GitHub's 100 MB per-file limit, ready for direct GitHub Pages deployment without needing external video hosting; optional `YOUTUBE_IDS` config is also included at the bottom of `index.html`).

## Local Preview
```bash
cd /Users/dell/Desktop/视频/website
python3 -m http.server 8088
# Open http://localhost:8088
```
