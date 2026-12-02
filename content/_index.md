---
title: ""
summary: ""
date: 2026-06-22
type: landing

sections:
  - block: resume-biography-3
    id: about
    content:
      username: me
      text: ""
      button:
        text: Download CV
        url: uploads/MAQian_Resume.pdf
      headings:
        about: Biography
        education: Education
        interests: Interests
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: markdown
    id: news
    content:
      title: News
      subtitle: ""
      text: |-
        **Nov. 2026** — I was recognized as a [Top Reviewer at the Learning on Graphs Conference (LoG) 2026](https://logconference.org/awards/#top-reviewers).

        **Nov. 2026** — I am looking for a **Summer 2027 research internship** in vision-language models, multimodal RAG, and reliable reasoning. Please [get in touch](mailto:maq5@rpi.edu?subject=Summer%202027%20Research%20Internship) if there is a potential fit!

        **Sept. 2026** — I presented our work on auditing, repairing, and augmenting knowledge-based VQA benchmarks at **ECCV 2026** in Malmö, Sweden. [Photos from the conference and Copenhagen](/gallery/#eccv-2026).

        **Aug. 2026** — I am honored to be recognized as a [KDD 2026 Best Reviewer](https://kdd2026.kdd.org/kdd-best-reviewers/) for both the [Research Track](https://kdd2026.kdd.org/kdd-best-reviewers/#research) and the [Datasets & Benchmarks (D&B) Track](https://kdd2026.kdd.org/kdd-best-reviewers/#db).
    design:
      columns: "1"
      spacing:
        padding: ["3rem", 0, "3rem", 0]

  - block: markdown
    id: research
    content:
      title: Research
      subtitle: ""
      text: |-
        I study reliable multimodal reasoning, particularly how VLMs ground visual evidence, integrate external and internal knowledge, and decide when the evidence is sufficient to answer.

        My current work focuses on **evidence and decisions in vision-language models**: how visual evidence informs predictions, when models should abstain, and how to evaluate and improve these decisions. I use controlled experiments and mechanistic analysis to understand the gap between recognizing an entity and deciding to answer.

        I am interested in how foundation models ground non-textual structure, visual entities, and external knowledge. Before moving toward multimodal RAG and KB-VQA, I worked on graph learning, graph self-supervised learning, graph foundation models, spatio-temporal forecasting, time-series modeling, and urban computing.
    design:
      columns: "1"
      spacing:
        padding: ["3rem", 0, "3rem", 0]

  - block: markdown
    id: publications
    content:
      title: Publications
      subtitle: ""
      text: |-
        1. **Qian Ma**, S M Rayeed, Charles V. Stewart, Qiong Wu, Yao Ma. *Identifying and Resolving Pitfalls of Knowledge-Based VQA Benchmarks: Auditing, Repairing, and Augmenting.* ECCV 2026.
        2. **Qian Ma**, Qiong Wu, Zhengyi Zhou, Yao Ma. *Ground Then Rank: Revisiting Knowledge-Based VQA with Training-Free Entity Identification.* ACL 2026 Findings.
        3. **Qian Ma**, Haitao Mao, Jingzhe Liu, Zhehua Zhang, Chunlin Feng, Yu Song, Yihan Shao, Yao Ma. *Do Neural Scaling Laws Exist on Graph Self-Supervised Learning?* LoG 2024.
        4. **Qian Ma**, Hongliang Chi, Hengrui Zhang, Kay Liu, Zhiwei Zhang, Lu Cheng, Suhang Wang, Philip S. Yu, Yao Ma. *Overcoming Pitfalls in Graph Contrastive Learning Evaluation: Toward Comprehensive Benchmarks.* ACM SIGKDD Explorations, 2025.
        5. **Qian Ma**, Haitao Mao, Zhehua Zhang, Qiong Wu, Zhengyi Zhou, Yao Ma. *Cross-Domain GraphWalker: Harnessing LLMs for Graph Structure Learning.* Under review.
        6. **Qian Ma**, Zijian Zhang, Xiangyu Zhao, Haoliang Li, Hongwei Zhao, Yiqi Wang, Zitao Liu, Wanyu Wang. *Rethinking Sensors Modeling: Hierarchical Information Enhanced Traffic Forecasting.* CIKM 2023.
        7. Zijian Zhang, Xiangyu Zhao, Qidong Liu, Chunxu Zhang, **Qian Ma**, et al. *PromptST: Prompt-Enhanced Spatio-Temporal Multi-Attribute Prediction.* CIKM 2023.

        See my [Google Scholar profile](https://scholar.google.com/citations?user=hBic7eMAAAAJ) for updates.
    design:
      columns: "1"
      spacing:
        padding: ["3rem", 0, "3rem", 0]

  - block: markdown
    id: misc
    content:
      title: Misc
      subtitle: ""
      text: |-
        Outside research, I enjoy photography, cooking, and games. Conference trips are also a chance to explore somewhere new with my camera—recent stops include [Malmö and Copenhagen](/gallery/#eccv-2026) and [San Diego](/gallery/#acl-2026).
    design:
      columns: "1"
      spacing:
        padding: ["3rem", 0, "3rem", 0]

  - block: markdown
    id: gallery
    content:
      title: Gallery
      subtitle: ""
      text: |-
        A few moments from ECCV 2026 and a visit to Copenhagen, September 2026.

        [ECCV 2026 · Malmö & Copenhagen](/gallery/#eccv-2026) · [ACL 2026 · San Diego](/gallery/#acl-2026)
    design:
      columns: "1"
      spacing:
        padding: ["3rem", 0, "1rem", 0]

  - block: gallery
    id: gallery-highlights
    content:
      items:
        - src: media/albums/eccv-2026-malmo/conference/02-conference-venue.jpg
        - src: media/albums/eccv-2026-malmo/malmo/03-oresund-sunset.jpg
        - src: media/albums/copenhagen-2026/04-nyhavn.jpg
    design:
      layout: grid
      columns: 3
      gap: md
      aspect_ratio: landscape
      caption_position: overlay
      lightbox: true
      hover_zoom: true
      spacing:
        padding: ["1rem", 0, "3rem", 0]

  - block: contact-info
    id: contact
    content:
      title: Contact
      subtitle: ""
      visit_title: Affiliation
      connect_title: Connect
      username: me
      address:
        lines:
          - Department of Computer Science
          - Rensselaer Polytechnic Institute
          - Troy, NY, United States
      email: maq5@rpi.edu
      phone: "+1 518-308-3995"
      social:
        - icon: academicons/google-scholar
          url: https://scholar.google.com/citations?user=hBic7eMAAAAJ
        - icon: brands/github
          url: https://github.com/VAN-QIAN
        - icon: brands/linkedin
          url: https://www.linkedin.com/in/qian-ma-939269274/
        - icon: hb/cv
          url: uploads/MAQian_Resume.pdf
      show_form: false
    design:
      css_class: "bg-gray-50 dark:bg-gray-900"
      spacing:
        padding: ["3rem", 0, "3rem", 0]
---
