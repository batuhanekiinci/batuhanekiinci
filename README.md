# Batuhan Ekinci

**Computer Engineer | Cloud Security & Backend Engineering**

I studied Computer Engineering at Eskişehir Technical University and have worked in cloud
technologies at Arçelik Global and in system administration and cloud at Beko Corporate. I like
software that stays correct when things go wrong: networks that fail, permissions that are too
broad, models that make things up.

[LinkedIn](https://www.linkedin.com/in/batuhanekinci/)

## Experience

**System Administrator and Cloud Technologies Intern**<br>
Beko Corporate · Remote · July 2024 – August 2024

- Supported server and network infrastructure administration.
- Assisted with backup and disaster recovery processes.
- Worked with operating system and application installation and configuration.

**Cloud Technologies Candidate Engineer**<br>
Arçelik Global · Remote · December 2023 – June 2024

- Contributed to developing and maintaining cloud solutions.
- Supported secure data storage and cloud operations.
- Contributed to modular cloud system design and deployment.
- Assisted with infrastructure security and application deployment issues.

## Education

**Bachelor of Computer Engineering**<br>
Eskişehir Technical University

**Erasmus exchange**<br>
Silesian University of Technology, Poland

## Projects

Personal projects, each with automated tests, CI and documented limitations.

### [hookrelay](https://github.com/batuhanekiinci/hookrelay): webhook delivery service

Signs each event, delivers it to subscribed endpoints and retries failures with backoff before
dead-lettering. Includes idempotent publishing, role-based API keys and SSRF checks designed to
counter DNS rebinding. CI smoke tests it with Docker Compose and on a temporary Kubernetes test
cluster; it has not been deployed to a cloud provider.

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Docker` `Kubernetes`

### [iamlint](https://github.com/batuhanekiinci/iamlint): AWS IAM policy linter

Checks IAM policy JSON offline for known privilege escalation combinations, public principals and
GitHub OIDC trust that is not scoped to a repository. Reports in text, JSON, Markdown or SARIF, and
can fail a CI pipeline at or above a chosen severity. Usable as a GitHub Action.

`Python` `AWS IAM` `SARIF` `GitHub Actions`

### [citeproof](https://github.com/batuhanekiinci/citeproof): document Q&A with checked citations

Answers questions about your documents and discards any claim whose quote is not found in the
source. Includes BM25 retrieval written from scratch, an offline baseline and an evaluation set that
runs in CI. The Claude API adapter is tested offline only and has not been run against the live API.

`Python` `RAG` `Claude API` `SQLite`

## Toolbox

**Used in the projects above:** Python, SQL (PostgreSQL, SQLite), REST APIs, Docker, Kubernetes,
GitHub Actions, AWS IAM, Git

**Background knowledge:** AWS, Azure, Google Cloud, Java, JavaScript, HTML, CSS, C, C++, C#, Flask,
PyTorch
