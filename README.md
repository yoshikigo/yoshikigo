<div align="center">

# Hi, I'm Henri 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=30BA78&center=true&vCenter=true&width=620&lines=Building+AI+agent+workflows;Local+LLMs+with+human+approval;Linux+and+Kubernetes+in+production" alt="Building AI agent workflows" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Henri_Wu-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/henri-wu-423482251/)
[![Email](https://img.shields.io/badge/Email-yoshikigo97%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yoshikigo97@gmail.com)
![Location](https://img.shields.io/badge/Location-Taiwan-30BA78?style=for-the-badge)
![Languages](https://img.shields.io/badge/中文-English-0C322C?style=for-the-badge)

</div>

## About me

I build AI agent workflows and run them on infrastructure I manage myself. In my proof-of-concept (PoC) projects, local models do the routine work, stronger models review it, and a person approves anything that matters.

By day I am an infrastructure engineer working with SUSE Linux, Rancher and Kubernetes, so I care about what happens after the demo: deployment, monitoring, failure handling and cost.

白天是 SUSE Linux 與 Kubernetes 基礎架構工程師，業餘用 PoC 專案打造能實際運作的 AI agent 工作流。

**Highlight:** day-to-day operations for Rancher and around **700 VMs**.

## What I work on

| Area | What I do |
|:--|:--|
| 🤖 **Agent workflows** | Draft and review loops between local models and Claude, model routing by difficulty, human approval steps |
| 📏 **Evaluation and tracing** | Fixed test sets scored by code, before-and-after comparisons, Langfuse traces, Prometheus metrics |
| 🧠 **Local AI** | Ollama, speech recognition and vision models on my own GPUs, with fallbacks when a model is down |
| ☸️ **Platforms** | Rancher and RKE2 on vSphere, Podman Quadlet, SUSE Multi-Linux Manager |
| 🔒 **Security** | STIG-style hardening on SLES and RHEL, audit scripting in Bash |

## Tech stack

**AI**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-4A5568?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**Systems**

![SUSE](https://img.shields.io/badge/SUSE-0C322C?style=for-the-badge&logo=suse&logoColor=30BA78)
![Red Hat](https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white)

**Containers and virtualization**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Rancher](https://img.shields.io/badge/Rancher-0075A8?style=for-the-badge&logo=rancher&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![vSphere](https://img.shields.io/badge/vSphere-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)

**Scripting and tools**

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

## Featured projects

| Project | What it is |
|:--|:--|
| 🖨️ [**3d_printing_ai_workflow**](https://github.com/yoshikigo/3d_printing_ai_workflow) | Turns a 3D model or a text description into a finished print. A local model proposes settings, Claude reviews them, and I approve every print. Includes evals and layered camera checks. |
| 🍱 [**food-photo-agent**](https://github.com/yoshikigo/food-photo-agent) | A local vision model estimates calories from a meal photo and Claude reviews it. Corrections feed the next estimate, and reviews drop to spot checks once the local model is close enough. |
| 🖥️ [**ai-ops-monitor**](https://github.com/yoshikigo/ai-ops-monitor) | One-page monitor for a Linux AI host, with a read-only assistant that queries Prometheus itself before it answers. |
| 🎙️ [**speakr-stack**](https://github.com/yoshikigo/speakr-stack) | Self-hosted meeting transcription on a local GPU, with 3 speech models covering Taiwanese Mandarin and Taiwanese. Runs on rootless Podman Quadlet. |
| 📈 [**finance-terminal**](https://github.com/yoshikigo/finance-terminal) | Self-hosted market dashboard for Taiwan and US stocks. 9 container images on a single Linux host, with all LLMs running locally by default. |
| 🎤 [**asr_karaoke_machine**](https://github.com/yoshikigo/asr_karaoke_machine) | Self-hosted karaoke pipeline: vocal separation, speech recognition and word-level lyric alignment on a local GPU. |
| 🩹 [**SUSE-Patches-Collector**](https://github.com/yoshikigo/SUSE-Patches-Collector) | Exports important and critical SUSE patches to Excel. Fork of [jtr860830's project](https://github.com/jtr860830/SUSE-Patches-Collector), with my own scripts added. |

## Certifications

[![SCDS](https://img.shields.io/badge/SCDS-SUSE_Multi--Linux_Manager-FE7C3F?style=for-the-badge&logo=suse&logoColor=white)](https://badges.suse.com/190f4d16-5407-4c7f-8933-0ffa5ccc9f9d)
![CKA, 2023 to 2026](https://img.shields.io/badge/CKA_%282023%E2%80%932026%29-Certified_Kubernetes_Administrator-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![SCA](https://img.shields.io/badge/SCA-SUSE_Certified_Administrator-0C322C?style=for-the-badge&logo=suse&logoColor=30BA78)

## Let's connect

Happy to talk about agent workflows, evaluating LLMs, local models, or running all of it on Linux and Kubernetes. Reach me on [LinkedIn](https://www.linkedin.com/in/henri-wu-423482251/) or at [yoshikigo97@gmail.com](mailto:yoshikigo97@gmail.com).

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=yoshikigo&style=flat-square&color=30BA78)

<sub>Last updated: December 2026</sub>

</div>
