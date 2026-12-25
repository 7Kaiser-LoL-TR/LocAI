# LocAI

**LocAI** is a 100% locally running, trainable, and extensible AI system architecture built from scratch with zero external API dependencies.

> **Development Status:** This project is currently in its early development (alpha/prototype) stage. While it features a lightweight (~1M parameter) experimental model with ongoing improvements, its core system architecture, offline/online research capabilities, and automated project/code generation functions operate reliably.

---

## 🎥 Architecture Walkthrough & Demo Video

Click the thumbnail below to watch the full system architecture walkthrough and live demo on YouTube:

[▶️ Click Here to Watch the LocAI Architecture Walkthrough & Demo Video](https://www.youtube.com/watch?v=3cGDFCfTTVM)

<img width="1892" height="913" alt="Ekran görüntüsü 2026-12-25 125414" src="https://github.com/user-attachments/assets/95c762f9-7854-44b7-b7c1-d94b66e348a9" />

---

## 🏗️ Modular System Architecture

Built primarily in **C++** (supported by PowerShell and Python automation scripts), LocAI operates through a central `.exe` interface communicating with modular `.dll` libraries across distinct layers:

* **LocAI Home (UI Layer):** The user-facing chat interface handling window management, keyboard events, visual components, and forwarding user prompts to the core engine.
* **LocAI Core (Central Brain):** Analyzes incoming requests, breaks them down into tasks, and coordinates communication across all modules.
* **Generative & Code Synthesis:** Handles tokenization, local text generation, and source code synthesis (capable of generating complete project structures, `.sln`, `.cpp`, `.h`, and `.json` files packaged into `.zip` archives).
* **Simulation Lab:** An R&D sandbox where multiple algorithm candidates compete, undergo virtual testing, and pass through a 3-stage refinement filter before selection.
* **Memory:** Manages short-term conversation context and long-term verified experiences, allowing the system to learn from past errors.
* **Research:** Supports both **Online** (web & academic sources) and **Offline** (local documents & trained knowledge base) information retrieval within strict security boundaries.
* **Data & File Gateway:** Manages high-speed CPU/GPU memory traffic, file parsing (PDF, TXT), format conversion, and safe data exchange between `.dll` modules.
* **LocAI Control & Test:** Ensures system stability, dependency management, live runtime logging, and automated regression/performance testing.

---

## 🚀 Key Highlights

* **Zero External APIs or Wrappers:** Does not rely on OpenAI, Anthropic, or external model runners like Ollama—everything runs natively on x64 hardware.
* **Online & Offline Modes:** Switch seamlessly between internet-assisted research and 100% air-gapped local execution.
* **Privacy First:** Zero data leaves your machine.

---

## 📌 Notes

* This repository serves as an educational showcase and architectural overview of **LocAI**.
* Updates will be shared here as the model and modules continue to evolve.
