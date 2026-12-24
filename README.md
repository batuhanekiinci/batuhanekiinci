# Batuhan Ekinci

**Computer Engineer. Backend, cloud infrastructure, automation and AI engineering.**

I studied Computer Engineering at Eskişehir Technical University and worked with the Cloud
Infrastructure, Security & Identity team at Arçelik Global as a Candidate Engineer. I like software
that stays correct when things go wrong: networks that fail, permissions that are too broad, models
that make things up.

[LinkedIn](https://www.linkedin.com/in/batuhanekinci/)

## Projects

Personal projects, each with tests, CI and a list of what it does not do.

### [hookrelay](https://github.com/batuhanekiinci/hookrelay): reliable webhook delivery

Publish an event once; it is signed, delivered and retried until it arrives or is dead-lettered.
Durable leases over PostgreSQL, idempotent publishing, role-based API keys and SSRF protection
that holds up against DNS rebinding. CI smoke tests it with Docker Compose and on a throwaway
Kubernetes cluster.

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Docker` `Kubernetes`

### [iamlint](https://github.com/batuhanekiinci/iamlint): AWS IAM policy linter

Finds privilege escalation combinations, public principals and unscoped GitHub OIDC trust in
policy files, offline, and fails the pipeline with SARIF output. Usable as a GitHub Action.

`Python` `AWS IAM` `SARIF` `GitHub Actions`

### [citeproof](https://github.com/batuhanekiinci/citeproof): document Q&A with checked citations

Answers questions about your documents and discards any claim whose quote is not in the source.
BM25 retrieval written from scratch, an offline baseline, a Claude adapter and an evaluation
harness that gates CI.

`Python` `RAG` `Claude API` `SQLite`

## Experience

**Candidate Engineer, Cloud Infrastructure, Security & Identity Team**
Arçelik Global · remote · December 2023 – July 2024

## Education

**B.Sc. in Computer Engineering**, Eskişehir Technical University · graduated June 2024
Includes Erasmus study experience in Poland.

## Toolbox

| | |
| :-- | :-- |
| **In the projects above** | Python, SQL databases, REST APIs, Docker, Kubernetes, GitHub Actions, AWS IAM, Git |
| **Also in my background** | Java, JavaScript, HTML, CSS, C, C++, C#, Flask, PyTorch, AWS, Azure, Google Cloud |
