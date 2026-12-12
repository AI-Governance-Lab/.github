<p align="center">
  <img src="https://raw.githubusercontent.com/AI-Governance-Lab/.github/main/profile/assets/ai-governance-hero-flow.svg" alt="AI Governance Lab: how the portfolio projects connect" width="100%" />
</p>

<h1 align="center">AI Governance Lab</h1>

<p align="center">
  <strong>The personal engineering portfolio of <a href="https://www.linkedin.com/in/marian-rop">Marian Ropota</a>:</strong> self-hosted AI platforms, LLM gateways and governance, GPU inference, and quantum experiments. Everything is open source and runs from the code in these repositories.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marian-rop"><img src="https://img.shields.io/badge/LinkedIn-Marian_Ropota-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="https://www.credly.com/users/marian-ropota/badges/credly"><img src="https://img.shields.io/badge/Certifications-Credly-FF6B00?style=flat-square&logo=credly" alt="Credly" /></a>
  <img src="https://img.shields.io/badge/License-Apache_2.0-22C55E?style=flat-square" alt="Apache 2.0" />
</p>

<p align="center"><em>Personal open-source projects. Views and code are my own and don't represent any employer.</em></p>

---

## Projects

Ordered by maturity. Each one runs standalone; several can share the LiteLLM gateways from the hub.

| Project | Useful for | Stack | Since | Maturity |
| :--- | :--- | :--- | :-: | :--- |
| **[`private-enterprise-ai-hub`](https://github.com/AI-Governance-Lab/private-enterprise-ai-hub)** | A self-hosted, multi-user AI workspace: one chat UI, two LiteLLM gateways (people on `:4000`, coding agents on `:4001`), five model providers, document OCR, and a CAD-to-Excel service. Data stays on your own server. | Open WebUI, LiteLLM, Apache Tika, FastAPI, Podman, systemd | Oct 2026 | In daily use |
| **[`ai-operations-portal`](https://github.com/AI-Governance-Lab/ai-operations-portal)** | One auditable entry point in front of several LLM providers: masks PII and secrets before prompts leave your network, checks answers with judge models, keeps a hash-chained audit log, enforces per-tenant budgets, and exports Prometheus metrics. Open-core, with plugin interfaces. | FastAPI, React 18, LiteLLM, Prometheus, Grafana | Nov 2026 | v1.0, tested in CI (Python 3.10–3.12) |
| **[`nvidia-nim-enterprise-patterns`](https://github.com/AI-Governance-Lab/nvidia-nim-enterprise-patterns)** | Sizing GPUs for 7B–70B models and testing NIM containers on short-lived GCP Spot GPUs. A cached TensorRT-LLM engine cuts restarts from 235 s to under 25 s on an L4. | NVIDIA NIM, TensorRT-LLM, Triton, Terraform, K3s/Helm | Oct 2026 | Benchmarked on L4 |
| **[`quantum-biomed-research-engine`](https://github.com/AI-Governance-Lab/quantum-biomed-research-engine)** | A worked example of governed AI for clinical R&D text: PHI de-identification before any model call, three concurrent judges with human review on risk, a hash-chained ledger modeled on 21 CFR Part 11, and per-study budgets. Includes an illustrative VQE screening module. | FastAPI, Pydantic v2, React 18, Qiskit, K3s/Helm | Nov 2026 | Reference implementation |
| **[`governed-quantum-agents`](https://github.com/AI-Governance-Lab/governed-quantum-agents)** | Turning a plain-English problem into a quantum circuit (VQE, QAOA, Grover, QSVM) on Cirq or Qiskit simulators, with a judge model from a different vendor auditing every step. | Cirq, Qiskit Aer, FastAPI, React 18, LiteLLM, K3s/Helm | Jul 2026 | Experimental (v2.0) |

`ai-operations-portal` has a private companion repository with personal R&D extensions that plug into its public interfaces.

```mermaid
flowchart LR
    Users["Chat users and coding agents"] --> GW
    Apps["quantum-biomed-research-engine<br/>governed-quantum-agents"] --> GW
    Clients["Any OpenAI-compatible client"] --> Portal["ai-operations-portal<br/>masking, judges, audit log, metrics"]
    Portal --> GW["private-enterprise-ai-hub<br/>LiteLLM gateways :4000 / :4001"]
    GW --> Cloud["Cloud model APIs<br/>Vertex AI, Bedrock, Mistral"]
    GW --> GPU["Self-hosted GPUs<br/>nvidia-nim-enterprise-patterns"]
```

---

## Reusing these patterns

All public repositories are licensed under **Apache 2.0**: you can copy, adapt and use the code, including at work, as long as you keep the license and notices. Patterns that tend to be useful on their own:

- **Two LiteLLM gateways**, one for people and one for coding agents, so a redeploy or a runaway agent doesn't affect chat users ([hub](https://github.com/AI-Governance-Lab/private-enterprise-ai-hub)).
- **Reversible PII masking** with per-tenant HMAC markers, re-hydrated only inside your network ([portal](https://github.com/AI-Governance-Lab/ai-operations-portal)).
- **Judge panels** that run concurrently and send low-consensus answers to a human ([portal](https://github.com/AI-Governance-Lab/ai-operations-portal), [biomed](https://github.com/AI-Governance-Lab/quantum-biomed-research-engine)).
- **Hash-chained SQLite audit logs** that make tampering detectable ([biomed](https://github.com/AI-Governance-Lab/quantum-biomed-research-engine)).
- **Cached TensorRT-LLM engines** on host or PVC storage for fast warm restarts ([NIM patterns](https://github.com/AI-Governance-Lab/nvidia-nim-enterprise-patterns)).
- **Pre-deploy guards** in shell: schema checks and automatic backups before a container upgrade ([hub `run.sh`](https://github.com/AI-Governance-Lab/private-enterprise-ai-hub)).

Issues and forks are welcome. These are solo-maintained projects, so external pull requests aren't merged.

Where a project models a regulation (HIPAA, 21 CFR Part 11, GDPR, EU AI Act, ISO/IEC 42001), the controls are modeled on that text for learning purposes. Nothing here is validated or certified.

---

## Earlier labs (2025 to early 2026)

Smaller, single-topic labs. Most of what they explore was later folded into the projects above.

| Repository | Topic | Since |
| :--- | :--- | :-: |
| [`k8s-ollama-fastapi-demo`](https://github.com/AI-Governance-Lab/k8s-ollama-fastapi-demo) | Local LLM serving with Ollama and FastAPI on Kubernetes | Jul 2025 |
| [`k8s-ai-agent-multicloud-rag-iac`](https://github.com/AI-Governance-Lab/k8s-ai-agent-multicloud-rag-iac) | Kubernetes agent with Qdrant RAG and guarded Terraform runner jobs (AWS EKS, Rancher) | Aug 2025 |
| [`k8s-evidently-demo`](https://github.com/AI-Governance-Lab/k8s-evidently-demo) | Data drift and model quality monitoring with Evidently, Prometheus and Grafana | Aug 2025 |
| [`k8s-mlfow-demo`](https://github.com/AI-Governance-Lab/k8s-mlfow-demo) | MLflow 3.x on K3s with PostgreSQL and MinIO | Sep 2025 |
| [`k8s-ai-agents-demo`](https://github.com/AI-Governance-Lab/k8s-ai-agents-demo) | Containerized agent services with Qdrant and FastAPI on Kubernetes | Sep 2025 |
| [`k8s-mlflow-rancher-desktop`](https://github.com/AI-Governance-Lab/k8s-mlflow-rancher-desktop) | MLflow 3.x on Rancher Desktop for a laptop setup | Oct 2025 |
| [`vertex-ai-cloudrun-demo`](https://github.com/AI-Governance-Lab/vertex-ai-cloudrun-demo) | Vertex AI embeddings and Gemini endpoints on Cloud Run, scaling to zero | Nov 2025 |
| [`vertex-ai-pipeline-demo`](https://github.com/AI-Governance-Lab/vertex-ai-pipeline-demo) | Kubeflow Pipelines v2 on Vertex AI Pipelines with artifact lineage | Dec 2025 |
| [`vertex-ai-agentbuilder-demo`](https://github.com/AI-Governance-Lab/vertex-ai-agentbuilder-demo) | Vertex AI Agent Builder, Reasoning Engine and the Agent Development Kit | Dec 2025 |
| [`s4hana-ai-agent-openshift`](https://github.com/AI-Governance-Lab/s4hana-ai-agent-openshift) | Agent that automates SAP S/4HANA provisioning on IBM Cloud PowerVS and OpenShift with watsonx.ai, RAG and Terraform | Jan 2026 |

---

## Skills practiced

- **LLM platforms and governance:** LiteLLM, Open WebUI, judge-model evaluation, PII masking, audit logging, Pydantic v2 schemas, Evidently, MLflow
- **Model serving:** NVIDIA NIM, TensorRT-LLM, Triton, vLLM, Ollama; Vertex AI, Amazon Bedrock, Mistral, IBM watsonx.ai
- **Backend and UI:** Python (asyncio, FastAPI), React 18, SQLite, Prometheus, Grafana
- **Infrastructure:** Kubernetes, K3s, OpenShift, Helm, Terraform, Podman/Docker, systemd, GCP, AWS, IBM Cloud
- **Quantum computing:** Qiskit, Cirq, VQE, QAOA, Grover, QSVM, OpenQASM 2.0

---

## Author

**Marian Ropota**, Author · [LinkedIn](https://www.linkedin.com/in/marian-rop) · [Credly](https://www.credly.com/users/marian-ropota/badges/credly)
