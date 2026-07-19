# pipeline-poc

A proof-of-concept CI setup: a trivial Java app wired to a Jenkins "build on every commit" pipeline, with scripts to stand up Jenkins and Artifactory locally.

_Status: proof-of-concept (2021) · Java · Jenkins_

## What's here

- **`JenkinsFileCommit.groovy`** — a declarative Jenkins pipeline (checkout stage, build retention,
  15-minute timeout) intended to run on every commit.
- **`src/main/java/.../PipelineMain.java`** — the minimal Java app the pipeline builds and runs.
- **`startServers.sh` / `stopServers.sh`** — bring a local Jenkins (Docker) and JFrog Artifactory up
  and down.

## Notes

Exploratory scaffolding for a commit-triggered pipeline, not a finished template. `startServers.sh`
points at a specific local Docker image id and `$JFROG_HOME`, so adapt it to your machine before running.

---
Built by **Dustin Kendall** — production readiness & rescue for AI-built apps.
[dustinkendall.com](https://dustinkendall.com) · [LinkedIn](https://www.linkedin.com/in/dustinjkendall)
