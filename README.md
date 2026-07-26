<div align="center">
  <img src="https://deepvide.com/assets/apple-touch-icon.png" alt="DeepVide" width="120" style="border-radius: 12px; margin-bottom: 16px;" />

  # DeepVide

  **The Educational Operating System & Workspace for YouTube**

  [![Angular](https://img.shields.io/badge/Angular-v22+-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.io/)
  [![.NET Core](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://opensource.org/licenses/MIT)
  [![Status](https://img.shields.io/badge/Status-Zero--Allocation-success?style=flat-square)](#)

  [Website](https://deepvide.com) • [Features](#core-capabilities) • [Architecture](#technical-architecture) • [Contributing](#contributing)
</div>

---

YouTube is the largest open-source university on Earth, but its interface is aggressively optimized for passive consumption and algorithmic rabbit holes. It mixes 3-hour system design deep-dives with unskippable ads and short-form dopamine loops.

**DeepVide** is a high-utility software layer built to neutralize the noise. 

Engineered strictly for developers, researchers, and serious learners, it allows you to import any YouTube tutorial or massive playlist into a highly structured, distraction-free, native dark and light themes workspace. We don't host the videos; we provide the focus engine YouTube refuses to build.

---

## ⚡ Core Capabilities

- **Zero-Distraction Engine:** Complete suppression of the recommendation sidebar, Shorts carousels, and comment sections.
- **$O(1)$ Semantic Knowledge Search:** Stop scrubbing timelines. Query a concept and retrieve instant, timestamped jump-links across dozens of hours of technical content. 
- **Interactive Execution Workspaces:** Extracted terminal commands and code blocks render alongside the player, allowing you to copy, test, and execute code without losing your place.
- **Curriculum Resilience:** Background workers automate 30-day metadata sweeps, flagging missing videos and updating permissions without breaking your workspace hierarchy.

---

## 🏗️ Technical Architecture

DeepVide is built on a massive-scale, decoupled infrastructure emphasizing constant-time operations and zero-allocation memory pipelines.

### The Stack
* **Frontend SPA:** Angular v22+ utilizing signal-based reactivity, zoneless change detection, and $O(1)$ SSR state interception for instant client hydration.
* **Backend API Gateway:** High-performance .NET 10 Core handling robust JWT authentication and strict server-side validation.
* **Data Ingestion:** Hybrid C# batching workers utilizing the YouTube Data API v3, processing up to 50 complex payloads per unit without hitting daily quotas.

### Data Flow

```mermaid
graph TD
    A[User Pastes Playlist/URL] --> B[.NET 10 API Gateway]
    B --> C{Strict Payload Validation}
    C -->|Sanitized| D[Hybrid Ingestion Worker]
    D --> E[YouTube Data API v3]
    E --> F[Transcript Tokenization]
    F --> G[(O'1' In-Memory Index)]
    G --> H[Angular v22 Client State Hydration]
```
