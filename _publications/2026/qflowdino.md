---
title:          "QFlowDINO: One-Step Query Flow for Zero-Shote Open-Vocabulary Detection"
date:           2027-02-16 00:01:00 +0800
selected:       false
# pub:            ""
# pub_pre:        "Submitted to "
pub_post:       'Under review.'
# pub_last:       ' <span class="badge badge-pill badge-publication badge-success">Spotlight</span>'
pub_date:       "2027"
# semantic_scholar_id: 5e35a795ceb02400d69e4e83161cf4a8c545454f  # use this to retrieve citation count
abstract: >-
  We propose QFlowDINO, which generates prompt-specific content queries before decoding while retaining the selected reference boxes. Our key idea is to use the content features of text-selected encoder proposals as training targets for a continuous transport process in query space. Inspired by MeanFlow, QFlowDINO learns an interval-average velocity conditioned on text features and uses it to update the learnable queries in a single step at inference. We incorporate classifier-free guidance into the training target, so this update requires only one velocity-network evaluation. After fine-tuning on Objects365 from a pre-trained GroundingDINO checkpoint, QFlowDINO achieves zero-shot AP of 50.2 on COCO, 36.4 on LVIS, and 22.8 on ODinW. On LVIS, QFlowDINO with a single decoder layer performs on par with a six-layer GroundingDINO baseline.
cover:          /assets/images/covers/teaser.png
authors:
  - Yao Wei
  - Andrea Cavallaro
  - Changjae Oh
links:
  Webpage: https://qm-ipalab.github.io/FlowOVD/
---
