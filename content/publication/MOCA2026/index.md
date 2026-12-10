---
title: "MOCA: Multi-Object Clustering and Assembly with Rectified Point Flow"
authors:
- Nicolas Dickenmann
- Tao Sun
- Martin JJ. Bucher
- Jing Zhang
- Iro Armeni
date: "2026-12-08T00:00:00Z"
publishDate: "2026-12-08T00:00:00Z"
# 3 = Preprint / Working Paper
publication_types: ["3"]
publication: "arXiv:2612.13582"
publication_short: Preprint 2026
venue_label: Preprint 2026
abstract: "Fragments from multiple broken objects are often found mixed together with unknown object membership and count. Yet, existing learning-based shape assembly methods assume that fragments belong to a single object. We introduce MOCA, a model that jointly clusters and assembles fragments from an unknown number of objects into the final shapes. MOCA couples rectified point flow with object-membership prediction, learning a shared fracture-surface geometry prior for both clustering and assembly within a single model. To train and evaluate our approach, we also introduce MOCA-Benchmark, a set of metric-scale collections of up to ten objects built from four fracture datasets. On six-object collections, MOCA reaches 88.2% part accuracy and 0.92 adjusted Rand index (ARI), approaching existing single-object assembly methods given ground-truth groups and anchors, while two-stage pipelines built on existing methods reach at most 50.4%."
summary: "A single model that sorts mixed fragments from an unknown number of broken objects into groups and assembles each group into its shape."
tags:
- Shape Assembly
- Clustering
- Rectified Flow
featured: true
url_pdf: https://arxiv.org/pdf/2612.13582
url_code: https://github.com/GradientSpaces/MOCA
homepage_image: thumbnail.webp
visual_alt: "MOCA takes unposed fragments of multiple broken objects as a point cloud and assembles them into separate objects, each shown in its own color."
image:
  caption: "Given mixed fragments of several objects, MOCA clusters and assembles them in a single stage, without given anchors."
  focal_point: Center
  preview_only: false
links:
- name: Project
  url: https://moca-assembly.github.io/
- name: Model
  url: https://huggingface.co/gradient-spaces/MOCA
- name: Benchmark
  url: https://huggingface.co/datasets/gradient-spaces/MOCA
---
