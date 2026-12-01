# Dev Kumar — LLM Researcher Portfolio

Static, responsive portfolio tailored to the attached LLM Researcher résumé. The public page presents research and engineering work without implying Jane Street employment or naming a target employer. It contains all 18 professional experience bullets from the résumé, the user-provided project source links and only the demos supplied by the user. There is no LinkedIn link and no footer.

## Role and company research

The research points to a role focused on full-cycle LLM science: pre-training, mid-training and post-training; architecture, data, optimization and training dynamics; designing useful ablations; evaluating agent outputs carefully; and sharing technical learning. Jane Street's official machine-learning page describes a research-and-trading setting with large GPU resources, changing/noisy financial data, distributed-training and model-in-production work, and close collaboration among researchers, engineers and traders. Its public research illustrates the need for careful scaling methodology: the sequence-weighting study finds non-monotonic behavior across model size, while its memorization post explains how benchmark contamination can distort apparent predictive ability.

Those findings informed the portfolio's loop diagram (question → controlled ablation → scale/optimize → evaluate/learn), animated training-field background, agent-evaluation emphasis, and collaboration/teaching language. The experience metrics are résumé claims and are not presented as Jane Street results.

### Sources consulted

- [Jane Street — Machine Learning](https://www.janestreet.com/join-jane-street/machine-learning/)
- [Jane Street — Machine Learning Researcher, NYC](https://www.janestreet.com/join-jane-street/position/8576928002/)
- [Jane Street — Machine Learning Researcher, London](https://www.janestreet.com/join-jane-street/position/7246339002/)
- [Jane Street blog — A study of sequence weighting at scale](https://blog.janestreet.com/a-study-of-sequence-weighting-at-scale/)
- [Jane Street blog — Mitigating memorization in LLMs](https://blog.janestreet.com/mitigating-memorization-in-llms/)
- [Jane Street — What we do](https://www.janestreet.com/what-we-do/overview/)
- [LLM Researcher listing reference (third-party role mirror)](https://airagjobs.com/jobs/jane-street-llm-researcher-8964333002) — used to cross-check the specific pre/mid/post-training wording. The mirror reports the listing and its source feed, while Jane Street's official pages above support company/team context.

## Projects

The cards include all source repositories provided in the request. Technical Demo appears only for TradeSentinel, AskMyStore, Strangers and Oxide-HV, the four projects with demo URLs supplied. AgentEval links to the supplied Swift agent-evals repository. The résumé also describes AgentStore, but no separate repository URL was provided; the corresponding AskMyStore repository is listed from the user's project list and is not represented as the AgentStore codebase.

## Publish

GitHub Actions deploys the static site to GitHub Pages on pushes to `main`.
