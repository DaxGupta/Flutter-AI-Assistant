# 🤖 Flutter-AI-Assistant
A multi-turn AI chatbot built with Flutter, REST APIs, and Cubit (flutter_bloc) state management, featuring formatted Markdown responses and reactive UI states.

A cross-platform AI chatbot application built with **Flutter**, **REST APIs**, and **Cubit (`flutter_bloc`)** state management. It supports context-aware, multi-turn conversations with formatted Markdown responses and reactive UI states.

---

## ✨ Features

- 💬 **Multi-Turn Conversations:** Maintains full `user` and `model` message history so the AI remembers context across prompts.
- ⚡ **Reactive State Management:** Cleanly handles `Initial`, `Loading`, `Loaded`, and `Error` states using `flutter_bloc` (Cubit).
- 📝 **Rich Markdown Rendering:** Displays bold text, headings, bullet points, and code blocks cleanly using `gpt_markdown`.
- 🔐 **Secure API Key Management:** Loads credentials from a local `.env` file via `flutter_dotenv` so secrets are never committed to version control.
- 🚨 **Error Handling:** Displays user-friendly error notifications via `SnackBar` using `BlocConsumer`.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Framework** | Flutter |
| **Language** | Dart |
| **State Management** | `flutter_bloc` (Cubit) |
| **Networking** | `http` (REST POST API) |
| **Markdown UI** | `gpt_markdown` |
| **Environment Config** | `flutter_dotenv` |

---

## 📂 Project Structure

```text
flutter_ai_chatbot/
├── .env                        # Local API key (ignored by Git)
├── .gitignore                  # Excludes .env and build artifacts
├── pubspec.yaml                # Project dependencies and assets
├── README.md                   # Project documentation
└── lib/
    ├── main.dart               # App entry point & BlocProvider setup
    ├── cubit/
    │   ├── search_cubit.dart   # API integration & multi-turn chatList logic
    │   └── search_state.dart   # Initial, Loading, Loaded, and Error states
    └── ui/
        └── home_page.dart      # Search UI, BlocConsumer, and GptMarkdown view
