---
title: "DEFTer: Self-Improving Dexterous Manipulation under Hardware Failures"
authors:
- Jing Zhang
- Tao Sun
- Minghao Wang
- Jianhao Zheng
- Ludovic Righetti
- Chen Feng
- Iro Armeni
- Shuran Song
date: "2026-12-10T00:00:00Z"
publishDate: "2026-12-10T00:00:00Z"
# 3 = Preprint / Working Paper
publication_types: ["3"]
# Position in the homepage Preprints group; unweighted preprints follow, newest first.
weight: 1
publication: "Preprint, 2026"
publication_short: Preprint 2026
venue_label: Preprint 2026
equal_contribution: true
abstract: "Hardware failures from mechanical wear, thermal management, or unexpected interference can invalidate a dexterous hand's learned motions, even when the task itself remains achievable. We introduce DEFTer, a self-improvement framework that recovers dexterous manipulation skills under hardware failures from a single intact-human-hand demonstration. DEFTer leverages two LLM-based coding agents to iteratively adapt the retargeting cost and the sampling rule. Proposals are evaluated against continued training without the proposed changes, and those meeting fixed acceptance criteria guide subsequent iterations without additional failure-specific demonstrations. Preliminary simulations show recovery in tool use and cube rotation, with mean LEAP tool-use success rising from 8.4% to 69.7% across 11 failure embodiments while retaining intact-hand performance. On a real LEAP hand with restricted thumb motion, the adapted policy succeeds in 7 of 10 scissors trials, providing initial evidence of sim-to-real transfer under hardware failures."
summary: "A dexterous hand recovers tool-use skills after hardware failures from one human demonstration, with two coding agents adapting the motion reference and the training sampler."
tags:
- Dexterous Manipulation
- Reinforcement Learning
- Hardware Failures
featured: true
links:
- name: Project
  url: https://defter-dexhand.github.io/
homepage_image: thumbnail.webp
visual_alt: "Real-world scissors experiment on a LEAP hand with restricted thumb motion: the retargeting-guided RL baseline drops the scissors, while DEFTer approaches, grasps, lifts, and opens and closes them."
image:
  caption: "Starting from one intact human-hand demonstration, DEFTer recovers scissor use across actuation loss, motion restriction, and missing links, and transfers to a real LEAP hand with restricted thumb motion."
  focal_point: Center
  preview_only: false
---
