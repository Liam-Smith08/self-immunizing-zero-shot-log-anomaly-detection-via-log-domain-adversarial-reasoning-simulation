# Self-Immunizing Zero-Shot Log Anomaly Detection via Log-Domain Adversarial Reasoning Simulation

Authors: Liam Smith, James Brown

This repository hosts the public paper landing page, PDF, and source package for this manuscript.

## Public URLs

- Landing page: https://Liam-Smith08.github.io/self-immunizing-zero-shot-log-anomaly-detection-via-log-domain-adversarial-reasoning-simulation/
- PDF: https://Liam-Smith08.github.io/self-immunizing-zero-shot-log-anomaly-detection-via-log-domain-adversarial-reasoning-simulation/paper.pdf

## Abstract

We present Self-Immunizing Zero-Shot Log Anomaly Detection via Log-Domain Adversarial Reasoning Simulation, a full-stack approach for zero-shot log anomaly detection that is designed to remain reliable under realistic perturbations rather than only under clean evaluation. The central idea is to separate raw task evidence from certification signals, allowing the model to issue a confident prediction only when the supporting reasoning remains stable across controlled perturbation views. We instantiate this idea with a modular pipeline composed of semantic event parser, causal prompt constructor, adversarial trace simulator, consensus verifier, and we evaluate it on HDFS, BGL, Thunderbird. Across in-domain, shifted, and ablated settings, the proposed system delivers stronger aggregate performance and more stable failure behavior than prior baselines.

## Keywords

Zero-shot Anomaly Detection, Log Intelligence, Robustness Certification, LLM-based Diagnosis

## Files

- `index.html`: Google Scholar friendly landing page with citation meta tags.
- `paper.pdf`: camera-ready PDF for indexing and download.
- `citation.bib`: BibTeX entry for citation managers and repository visitors.
- `source/`: LaTeX source package and figures.
- `CITATION.cff`: repository citation metadata for GitHub.

## Publishing Checklist

1. Create a new public GitHub repository with this directory as the repository root.
2. Enable GitHub Pages from the `main` branch root.
3. If possible, bind a custom domain such as `papers.yourdomain.com`.
4. Verify that `https://Liam-Smith08.github.io/self-immunizing-zero-shot-log-anomaly-detection-via-log-domain-adversarial-reasoning-simulation/paper.pdf` is reachable without login and returns HTTP 200.
5. Add the landing-page URL to both authors' homepages and Google Scholar profiles.
6. Keep the page stable; do not rename the PDF or landing page after publishing.
