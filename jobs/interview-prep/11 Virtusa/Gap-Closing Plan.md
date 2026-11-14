---
title: Gap-Closing Plan
tags: [virtusa, plan, aks, cicd]
aliases: [Virtusa gaps, Virtusa gap plan]
---
# Gap-Closing Plan: Virtusa .NET Full Stack

> [!abstract] Definition (brief)
> The soft spots against the Virtusa mail, what to read first, and an honest sentence for each. None should be claimed as experience unless you have done it.

## 1. AKS and container apps
- **Learn first:** [[Linux Build and Deploy]], [[Load Balancing]] and [[Reverse Proxy]] for the ideas; then the Microsoft Learn AKS introduction. Containerize one small .NET API with a Dockerfile and, if time allows, deploy it to a local cluster.
- **Say honestly:** "I have not run AKS. I containerized TwentyOne with Docker Compose across NVIDIA, AMD and CPU variants, and I understand pods, deployments and services; I would pick up AKS on the job."

## 2. CI/CD ownership
- **Learn first:** an Azure DevOps YAML pipeline: build, test, publish, deploy to staging, approval. Re-read [[Quick Hits]].
- Confirm first whether you edited pipelines at NAF; if yes, use that instead.
- **Say honestly:** "I worked with Azure DevOps and Boards in an Agile team at NAF, and I know the stages of a pipeline."

## 3. OCI
- **Learn first:** map Azure concepts (compute, networking, managed database) to OCI names. Nothing more is worth doing until the recruiter says OCI is in use.
- **Say honestly:** "My cloud is Azure; the concepts carry over."

## 4. Healthcare domain
- **Learn first:** the basics of patient data privacy (HIPAA is named in most reviews of healthcare IT; confirm which rules this client follows).
- **Say honestly:** "My domain is fintech, where money data and audit trails are equally sensitive."

## 5. Location and notice
- Not a skill gap. The mail asks for candidates in Chennai serving notice till the first week of December, or immediate joiners (0-15 days). Ask the recruiter which applies before you spend time on the rest.
