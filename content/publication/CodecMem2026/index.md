---
title: "CodecMem: Fast and Adaptive Visual Memory for Video and World Models"
authors:
- Liyuan Zhu
- Chao Liu
- Julius Berner
- Tao Sun
- Ying Shen
- Shengyu Huang
- Tianye Li
- Amrita Mazumdar
- Rafał Karp
- Enting Liu
- Haithem Turki
- Gordon Wetzstein
- Iro Armeni
- Shalini De Mello
- Alex Trevithick
date: "2026-12-02T00:00:00Z"
publishDate: "2026-12-02T00:00:00Z"
# 3 = Preprint / Working Paper
publication_types: ["3"]
publication: "arXiv:2612.04174"
publication_short: Preprint 2026
venue_label: Preprint 2026
abstract: "We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory, which spans the whole history, in place of dense attention over every token of every past frame. On our benchmark that jointly tests retrieval, tracking, and spatial memory with up to 60 s of context, CodecMem ranks first among 12 compressed-memory baselines with 18× fewer inference FLOPs than dense attention, surpassing it on tracking beyond the training length. It also learns the best long-context policy among world action models (WAMs) on RoboMME, enables in-context learning over multiple trials, and preserves subject consistency better than dense attention in long video generation at lower cost."
summary: "A fast, adaptive video codec that gives video and world models a compact memory of their whole history, in place of dense attention over past frames."
tags:
- Video Models
- World Models
- Visual Memory
featured: true
url_pdf: https://arxiv.org/pdf/2612.04174
links:
- name: Project
  url: https://research.nvidia.com/labs/amri/projects/codecmem/
homepage_image: thumbnail.webp
visual_alt: "CodecMem overview: a tubelet codec selects patches of the history context where warping the previous reconstruction fails, and an autoregressive video model reads the resulting codec memory to generate future video or actions."
image:
  caption: "The codec stores tubelets only where warping its previous reconstruction fails, and an autoregressive video model reads this codec memory in place of every past frame."
  focal_point: Center
  preview_only: false
---
