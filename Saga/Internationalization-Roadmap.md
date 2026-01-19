# Internationalization (I18n) Roadmap

## Overview
Full support for multi-language (English/Turkish) experience across the entire Aura/Saga ecosystem. The system should dynamically adapt UI, content, and prompts based on the selected language.

## Requirements

### 1. UI Translation
-   **Static Text**: All titles, buttons, headers, and labels must be translated.
    -   *Scope*: Sidebar, Header, AIR windows (Note Taker, Youtube, etc.), Settings.
-   **Dynamic Content**: Project names, generated titles (if possible).

### 2. LLM / Prompt Engineering
-   **Context Passing**: The selected language (`'en'` | `'tr'`) must be passed as a core context parameter to the LLM (Gemini).
-   **Prompt Instructions**: "You are speaking in [LANGUAGE]. All your responses, titles, and generated content must be in [LANGUAGE]."
-   **Content Generation**:
    -   Chat responses.
    -   AIR Content (e.g., Plot summaries, Character descriptions, Tasks) must be generated in the target language.

### 3. State Handling
-   **No Retroactive Translation**: Existing chat history remains in its original language.
-   **Switchover**: Only *new* content (messages, AIR updates) generated *after* the toggle switch will be in the new language.

### 4. Implementation Strategy (Draft)
-   Use a lightweight i18n library (e.g., `i18next`) or a custom Context for translations.
-   Add `language` to the `ActiveState` sent to the backend `reflection` endpoint.
-   Update system prompts in `Aura/src/atmosphere/*/logic.ts` to respect the language variable.
