# DNA Foundation Models-Seminar Talk
60-minute M.Sc. seminar presentation tracing the architectural evolution of DNA Foundation Models - from local CNNs (DeepBind) and hierarchical Transformers (Enformer) to sub-quadratic long-context State Space Models (Evo) - applied to regulatory genomics and cross-species (mouse-to-human) cancer research.

# DNA Foundation Models: From Local Motifs to Genome-Scale Modeling

Slides and supporting notes for a 60-minute M.Sc. research seminar in **Machine Learning and Big Data** at The Open University of Israel.

## Overview

This seminar traces the architectural evolution of deep learning models in genomics, driven by the biological need to capture long-range gene regulation at single-nucleotide resolution. Framing the discussion around cross-species (mouse-to-human) cancer research and regulatory genomics, the talk examines how model architectures progressed from short, local sequence detectors to sub-quadratic, genome-scale foundation models—and critically evaluates statistical pattern matching versus causal biological understanding.

## Presentation Structure (60 Minutes)

1. **Motivation & Biological Context (10 min)**
   * Regulatory genomics, non-coding variants, and the translational gap between mouse cancer models and human disease.
   * Limitations of classical sequence-alignment and statistical methods.
2. **Generation 1 — Local Motif Detection with CNNs (10 min)**
   * *DeepBind* (Alipanahi et al., 2015): Learning transcription factor binding specificities directly from raw DNA sequences.
   * Bottleneck: Short receptive fields blind to distal regulatory elements.
3. **Generation 2 — Mid-Range Regulation & Hierarchical Transformers (15 min)**
   * *Enformer* (Avsec et al., 2021): Combining convolutional downsampling with multi-head self-attention to reach ~200 kb receptive fields.
   * Trade-off: Computational complexity ($O(L^2)$) and loss of single-base resolution via pooling.
4. **Generation 3 — Genome-Scale Context with State Space Models (15 min)**
   * *Evo* (Nguyen et al., 2024): Leveraging the *StripedHyena* architecture and implicit long convolutions ($O(L \log L)$) to model up to 131 kb+ at single-nucleotide resolution.
   * Implications for cross-species homology mapping and generative sequence design.
5. **Critical Discussion & Takeaways (10 min)**
   * Evolutionary conservation and statistical correlation vs. true epigenetic and 3D chromatin causality.
   * Open challenges and future directions.

## Core Papers Covered

* **DeepBind:** Alipanahi, B., Delong, A., Weirauch, M. T., & Frey, B. J. (2015). *Predicting the sequence specificities of DNA- and RNA-binding proteins by deep learning*. Nature Biotechnology, 33(8), 831–838.
* **Enformer:** Avsec, Ž., Agarwal, V., Visentin, D., Ledsam, J. R., Grabska-Barwinska, A., Taylor, K. R., ... & Kelley, D. R. (2021). *Effective gene expression prediction from sequence by integrating long-range interactions*. Nature Methods, 18(10), 1196–1203.
* **Evo:** Nguyen, E., Poli, M., Durrant, M. G., Kang, B., Katrekar, D., Li, D. B., ... & Hie, B. L. (2024). *Sequence modeling and design from molecular to genome scale with Evo*. Science, 386(6723).

## Repository Contents

Seminar slide deck (`.pdf`)

---

**Author:** Yair Ytshaki | M.Sc. Student in Machine Learning and Big Data, The Open University of Israel
