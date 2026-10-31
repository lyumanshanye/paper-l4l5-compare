# Paper L5 Model Comparison

Side-by-side L5 rewrites from DeepSeek-V4-Flash and Qwen3-235B-A22B for 30
traceable academic-paper samples. Both models receive the same source segment,
prompt, temperature, top-p, and generation limit.

## Open the review

- GitHub-native review: [review.md](review.md)
- Primary: https://lyumanshanye.github.io/paper-l4l5-compare/index.html
- Alternate path: https://lyumanshanye.github.io/paper-l4l5-compare/l5.html

The review is a self-contained static page. It shows each original paper segment
and both L5 rewrite diffs. L4 is intentionally excluded from the current UI.
Use the GitHub-native review when `github.io` is unavailable on the current
network; it renders entirely on `github.com` without JavaScript.

## Contents

- `index.html`, `l5.html`, and `paper30.html`: L5-only comparison page
- `review.md` and `reviews/`: GitHub-native comparison pages
- `results/`: inference results, samples, and retrieval manifest
- `scripts/`: reproducible retrieval, sampling, inference, and page-generation scripts

## CC 原版 L5 小样（2026-10-30）

- [12 条原文与改写对照及验证结果](cc-original-l5-20261030/README.md)
- [在线左右对照页面](https://lyumanshanye.github.io/paper-l4l5-compare/cc-original-l5-20261030/compare.html)

使用原版论文 L5 prompt 对 CC/技术文本试跑，包含质量抽查问题说明。
