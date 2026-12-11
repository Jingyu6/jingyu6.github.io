---
# Leave the homepage title empty to use the site title
title: ''
date: 2023-04-15
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: Bio
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  
  - block: markdown
    id: updates
    content:
      title: Updates
      text: |2-
        [2026.11] [Singularity Bench](https://infini-ai-lab.github.io/singularity-bench) is out! Check out how frontier agents score compared to strong human baselines on the holistic spectrum of AI development / research tasks. Feel free to try your agents on the benchmark! 

        [2026.10] Introduce [SEIS](https://arxiv.org/abs/2610.04646), where we show how our RSI system beats SoTA serving engines like vLLM, TensorRT-LLM, and SGLang in the single-request workload.

        [2026.09] Our [new paper](https://github.com/Jingyu6/rag-in-a-trenchcoat) is accepted to NeurIPS 2026, which shows that an embarrassingly simple RAG-based memory module can beat or perform similar to SOTA memory systems on BEAM 100K, EverMemBench, and LongMemEval-S. 

        [2026.08] Our paper Nemotron-Labs-Diffusion is accepted in EMNLP 2026!

        [2026.06] I'll be joining ByteDance Seed as a research scientist intern this summer. 

        [2026.05] New paper on tri-mode diffusion models got released! Check out the [tech report](https://d1qx31qr3h6wln.cloudfront.net/publications/Nemotron_Diffusion_Tech_Report.pdf?VersionId=1tm4XZATEzGV7cs51XAf.xmWupU20vYW) and [HF space](https://huggingface.co/collections/nvidia/nemotron-labs-diffusion). 

        [2026.05] Our paper [TiDAR](https://tidarlm.github.io/) got accepted to MLsys as Oral presentation!

        [2026.04] Three papers got accepted to ICML 2026! Checkout [PPD](https://arxiv.org/abs/2603.13358), [Efficient-DLM](https://arxiv.org/abs/2512.14067), and [Scaling Diffusion LLMs](https://arxiv.org/abs/2602.15014). 

        [2026.03] Checkout our new work - [PPD disaggregation](https://arxiv.org/abs/2603.13358), which adaptively routes prefill operation after the first-turn to prefill or prefill-capable decode nodes during LLM inference (simple but effective in satisfying various SLOs). 

        [2026.02] New paper [Scaling Beyond Masked Diffusion Language Models](https://arxiv.org/abs/2602.15014) out! Scaling laws on different families of diffusion LMs: perlexity != downstream performance. 

        [2026.01] ASAP Seminar [Talk](https://www.youtube.com/watch?v=d69iQ7fkFE4) and Discrete Diffusion Reading Group [Talk](https://www.youtube.com/watch?v=Is7h-sDGnno) on TiDAR as well as demo [webiste](https://tidarlm.github.io) are out. 

        [2025.11] [TiDAR](https://arxiv.org/abs/2511.08923v1) at Nvidia is out! As a sequence-level hybrid model that conducts parallel diffusion drafting and autoregressive sampling in a single forward, TiDAR is the first architecture to close the quality gap with AR models while delivering 4.71x to 5.91x more tokens per second. Stay tuned for the SGLang inference code release. 
        
        {{< spoiler text="Show More" >}}

        [2025.05] We introduce [HAMburger](https://github.com/Jingyu6/hamburger), a new model that redefines resource allocation for LLMs by generating multiple tokens per step with a single KV cache. 

        [2025.05] [Speculative Prefill](https://arxiv.org/abs/2502.02789) got accepted by ICML 2025! Feel free to try our code [here](https://github.com/Jingyu6/speculative_prefill). 

        [2025.03] I will join the Inference Optimization team at Nvidia as a research scientist intern in summer 2025. 

        [2025.02] New work released called Speculative Prefill, which increases LLM inference TTFT and maximal QPS! Feel free to check the paper and code. 

        [2024.10] Our survey paper got accepted by TMLR 2025!

        [2024.09] I'm starting my PhD at Uchicago, working with professor Ce Zhang. 
        
        [2024.08] Our paper got accepted by WACV 2025!
        {{< /spoiler >}}

  - block: experience
    id: experience
    content:
      title: Experience
      # Date format for experience
      #   Refer to https://docs.hugoblox.com/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Research Scientist Intern
          company: Seed @ ByteDance
          company_url: https://seed.bytedance.com/en
          company_logo: org_bytedance
          location: San Jose, CA
          date_start: '2026-06-08'
          date_end: ''
          description: |2-
            LLM Long context Pretrain:

              * Virtual width networks and hyper-connections
              * KV cache compression
              * Native TTS architecture

        - title: Research Scientist Intern
          company: Nvidia
          company_url: https://www.nvidia.com/en-us
          company_logo: org_nvidia
          location: Santa Clara, CA
          date_start: '2025-06-16'
          date_end: '2025-12-26'
          description: |2-
            Research on Diffusion LLMs: 
              
              * Scaling different types of DLLMs
              * Model distillation
              * Developing adaptive caching mechanism
              * Hybrid architecture

        - title: AI Resident
          company: Meta AI
          company_url: https://ai.meta.com
          company_logo: org_meta
          location: Menlo Park, CA
          date_start: '2022-09-01'
          date_end: '2023-09-01'
          description: |2- 
            Research on large language models:

              * CodeLlama: SOTA open sourced code generation LLMs
              * Llama 2 Long: effective context length extension of Llama 2 up to 32K

            Research on 3D computer vision:

              * Semantic 3D indoor scene synthesis, reasoning, and planning
              * Text-guided 3D human generation

        - title: Research Assistant
          company: ETH Zurich
          company_url: https://las.inf.ethz.ch/krausea
          company_logo: org_eth
          location: Zurich, Switzerland
          date_start: '2022-03-01'
          date_end: '2022-11-01'
          description: Student research assistant working on offline reinforcement learning algorithms that train with a mixture of trajectories sampled from multiple demonstrators. 

        - title: Machine Learning Engineer
          company: ByteDance
          company_url: https://www.bytedance.com/en
          company_logo: org_bytedance
          location: Beijing, China
          date_start: '2020-08-01'
          date_end: '2021-08-01'
          description: Worked on the search engine in Douyin's E-commerce platform from the very early stage, including the search index, data pipeline, retrieval module, and ranking deep models. 
          
        - title: Teaching Assistant
          company: Courant Institute, New York University
          company_url: https://cims.nyu.edu/dynamic
          company_logo: org_nyu
          location: New York, NY
          date_start: "2018-09-01"
          date_end: "2019-05-01"
          description: Tutored students on computer system organization. 
    design:
      columns: '2'
  
  - block: collection
    id: publications
    content:
      title: Papers
      filters:
        folders:
          - publication
      order: desc
      design:
        columns: '2'
        view: card
  
  - block: markdown
    id: academic_service
    content:
      title: Academic Service
      text: |2-
        Reviewer for NeurIPS 2026

        Reviewer for ICLR 2026

        Reviewer for ICML 2025, 2026 (Gold Reviewer)

        Reviewer for *How Far Are We From AGI* @ ICLR 2024

        Reviewer for *Long-Context Foundation Models (LCFM)* @ ICML 2024

  - block: markdown
    id: miscellaneous
    content:
      title: Miscellaneous
      text: |2-
        I was first trained as a game designer at [NYU Game Center](https://gamecenter.nyu.edu) during my undergrad and became increasingly more interested in CS and AI. Despite that, I'm still very interested in game dev, physically-based rendering, and game AI. 

        During my free time, I enjoy playing chess (my favorite [live-stream](https://www.youtube.com/@GMHikaru)), electric guitars (my favorite [instrumental band](https://www.youtube.com/@Polyphia)), and recently got obsessed with golf (a group of [chilled golfers](https://www.youtube.com/@GoodGood)). 
---
