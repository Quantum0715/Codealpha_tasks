<h1 align="center">Codealpha Tasks</h1>

<p align="center">
  <img src="./assets/GitHub_Repositories_Neon_Banner.png" alt="Codealpha Tasks Repositories" width="100%" />
</p>

A collection of three complete web projects: Rekor/OS, TransFlowStudio, and VelvetFAQ.

## Table of Contents

- [Introduction](#introduction)
- [Projects](#projects)
  - [Rekor/OS](#rekoros)
  - [TransFlowStudio](#transflowstudio)
  - [VelvetFAQ](#velvetfaq)
- [Project Workflows](#project-workflows)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)

## Introduction

This repository contains three independent, browser-first applications built for object detection and tracking, AI-assisted language translation, and privacy-focused FAQ/document intelligence.

**Live demos:** [Rekor/OS](https://rekor-os.lovable.app/) · [TransFlowStudio](https://transflowstudio-ms.vercel.app/) · [VelvetFAQ](https://velvet-ms.vercel.app/)

| Project | Purpose |
|---|---|
| [Rekor OS (Object Detection and Tracking)](<./Rekor OS ( Object Detection and Tracking )/>) | Browser-based multi-object detection and tracking for uploaded or live video |
| [TransFlowStudio (Language Translation Tool)](<./TransFlowStudio ( Language Translation Tool )/>) | AI language translation and writing studio supporting 42 languages |
| [VelvetFAQ (Chatbot for FAQs)](<./VelvetFAQ ( Chatbot for FAQs )/>) | Secure AI FAQ assistant with document and image RAG |

## Projects

### Rekor/OS

**Rekor/OS** is a privacy-first computer vision workspace that detects and tracks objects in uploaded videos, live camera streams, and newly recorded clips. It runs YOLOv10 ONNX models directly in the browser, uses an IoU-based tracker to stabilize identities and labels, and supports JSON, WEBM, and PNG exports.

**Main features**

- Uploaded, live, and recorded video modes
- YOLOv10 object detection across 80 COCO classes
- WebGPU acceleration with WebAssembly fallback
- Persistent multi-object tracking
- Side-by-side review and annotated exports

[Project README](<./Rekor OS ( Object Detection and Tracking )/README.md>)

### TransFlowStudio

**TransFlowStudio** is a precision translation and writing studio for 42 languages. It provides dual-pane translation, sentence repair, speech dictation and playback, language pronunciation, history, saved phrases, and browser-local storage.

**Main features**

- 42-language translation with auto-detection and RTL support
- OpenRouter and Google Gemini provider failover
- Grammar and sentence repair
- Voice input and text-to-speech
- Local history, saved phrases, and CSV/TXT export

[Project README](<./TransFlowStudio ( Language Translation Tool )/README.md>)

### VelvetFAQ

**VelvetFAQ** is a privacy-first AI FAQ and document intelligence studio. It accepts questions and uploaded documents or images, applies prompt-injection and PII safeguards, retrieves relevant document chunks, and answers with cited sources.

**Main features**

- PDF, DOCX, text, data, Markdown, and image RAG
- Dual client/server security guardrails
- NLP-assisted document chunk ranking
- OpenRouter free-model automatic failover
- Browser-local conversation history

[Project README](<./VelvetFAQ ( Chatbot for FAQs )/README.md>)

## Project Workflows

### Rekor/OS Workflow

```mermaid
flowchart LR
    A["Upload or Capture Video"] --> B["Hardware Probe"]
    B --> C["Load YOLOv10 ONNX Model"]
    C --> D["Extract and Infer Frames"]
    D --> E["IoU Multi-Object Tracking"]
    E --> F["Review and Export"]
```

### TransFlowStudio Workflow

```mermaid
flowchart LR
    A["Enter, Paste, Dictate, or Import Text"] --> B["Optional Sentence Repair"]
    B --> C["Validate and Cache Request"]
    C --> D["OpenRouter / Gemini Failover"]
    D --> E["Translation and Pronunciation"]
    E --> F["Save Locally or Export"]
```

### VelvetFAQ Workflow

```mermaid
flowchart LR
    A["Question or Document Upload"] --> B["Client and Server Security Checks"]
    B --> C["NLP Preprocessing and RAG Ranking"]
    C --> D["OpenRouter Free-Model Gateway"]
    D --> E["Sanitize and Format Answer"]
    E --> F["Save Conversation Locally"]
```

## Technology Stack

| Project | Frontend | Backend / API | AI and Processing | Storage / Deployment |
|---|---|---|---|---|
| **Rekor/OS** | React 19, TypeScript 5, TanStack Start, Tailwind CSS 4 | Vite 8, Nitro / Node.js | Transformers.js, YOLOv10 ONNX, WebGPU, WebAssembly, IoU tracker | Browser-local processing; Node production server |
| **TransFlowStudio** | React 19, TypeScript, Vite 8, Tailwind CSS 4, Motion | Node.js, Express 4, Vercel Functions | OpenRouter, Google Gemini, Web Speech API | Browser `localStorage`; Vercel |
| **VelvetFAQ** | React 19, TypeScript, Vite 8, Tailwind CSS 4, Three.js | Node.js, Express, Vercel Functions | OpenRouter, wink-nlp, Mammoth, PDF/document parsers | Browser `localStorage`; Vercel |

## Repository Structure

```text
Codealpha_tasks/
├── README.md
├── Rekor OS ( Object Detection and Tracking )/
│   └── README.md
├── TransFlowStudio ( Language Translation Tool )/
│   └── README.md
└── VelvetFAQ ( Chatbot for FAQs )/
    └── README.md
```

Each project directory retains its original source code, assets, configuration, and respected README.