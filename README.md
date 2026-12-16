<p align="center"> <img src="https://komarev.com/ghpvc/?username=mmaaaaz&label=PROFILE+VIEWS&color=ff5c5c&style=for-the-badge&abbreviated=true" alt="mmaaaaz" /> </p>

# Muhammad Maaz Uddin

I build retrieval systems, and the evaluation that decides whether they work.

I'm finishing a computer science degree at Salim Habib University in Karachi (UTC+5). Since 2021 I've worked remotely for clients in the US and EU, mostly on web products, and since 2024 on retrieval, benchmark auditing, and agents that have to finish a job without someone watching.

### Repositories

[gripv-audit](https://github.com/mmaaaaz/gripv-audit) checks the answer keys of GRIP-V, a video benchmark with a million questions. Each clip ships the parameters its scene was rendered from, so the verifier recomputes the answer in Python instead of asking a model to judge it. It covered 805,047 keys, and 66 of them were wrong. 22 of the 40 categories are checked exhaustively; the rest are partial, and the repo says which is which.

[evalkit](https://github.com/mmaaaaz/evalkit) is a command line harness for evaluating document extraction. It validates the dataset, enforces the dev and holdout splits, catches duplicate clusters that leak across them, writes a dataset card and a manifest, and fails CI when either goes stale. 44 tests.

[agi-eval-data](https://github.com/mmaaaaz/agi-eval-data) is a public page of 55,969 real world images where vision models fail, built from the dataset manifest on every sync. The counts are computed at build time, so they don't drift.

[maazu.dev](https://maazu.dev) is my site. It serves `llms.txt`, and `/ask` answers only from pages I have published. If the answer isn't in the corpus, it says so.

### Papers

Co-author on three. The replay verifier in the second one is mine.

[Geometric Parrots](https://arxiv.org/abs/2610.16170). 100,000 generated images and 600,000 questions across 34 domains, plus a measure of how often a model abandons a correct answer when a user or three simulated peers disagree with it.

[Watch, Don't Glance](https://arxiv.org/abs/2611.38033). GRIP-V: 40 video sub-benchmarks, 1,000,000 questions, and the verifier above.

[REMORA](https://arxiv.org/abs/2611.28026). A voice-first memory aid for people with memory loss, with a grounding contract that makes it abstain rather than invent. Accepted at IEEE TENCON 2026.

### Writing

[Testing AskSHU: a passing answer that was still wrong](https://maazu.dev/writing/testing-askshu/). 21 questions to a university assistant. 16 passed the scorer, and six of those were unusable.

[What reviewing my REMORA prototype taught me](https://maazu.dev/writing/remora-production-readiness/). I scored my own final year project 15% against a readiness checklist and published the six gaps.

[Verifying GRIP-V's answers with deterministic replay](https://maazu.dev/writing/verifying-grip-v/). Where replay stops being valid, and the bug I wrote before I found anyone else's.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Node](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/) [![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)](https://bun.sh/) [![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)](https://react.dev/) [![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)](https://workers.cloudflare.com/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)

Karachi, Pakistan (UTC+5) · [maazu.dev](https://maazu.dev) · [hello@maazu.dev](mailto:hello@maazu.dev) · [ORCID](https://orcid.org/0009-0000-9552-9916) · [OpenReview](https://openreview.net/profile?id=~Muhammad_Maaz_Uddin1) · [LinkedIn](https://linkedin.com/in/mmaaaaz)
