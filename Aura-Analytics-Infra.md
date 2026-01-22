# Analytics in Aura: The House vs. Blueprint Philosophy

## The Analogy
Think of the Aura ecosystem like building a home:

*   **Saga (Our Internal Product)**: This is **Our House**. We live here. We install cameras (Analytics) in the hallways to see which rooms are used most and where people get stuck. We own this data completely.
*   **Aura Starter ( The Product We "Sell")**: This is a **Blueprint**. We give this to developers so they can build *their own* houses.
*   **@minnai/aura (The Wiring)**: This is the electrical wiring in the walls. It carries the signals ("Switch flipped!", "Light on!"), but it doesn't *record* them.

## The "Good Practice" Architecture
To respect developer privacy and maintain a clean open-source ecosystem, we adhere to these rules:

1.  **No Hidden Cameras**: The core library (`@minnai/aura`) never "phones home" silently. It strictly emits signals locally.
2.  **Pre-Wired for Success**: The **Blueprint** (`aura-starter`) comes "pre-wired". We provide the `AnalyticsService` interface.
    *   **For the Developer**: They can plug in *their* security system (Their Firebase Keys) to track their own users.
    *   **For the Ecosystem**: By default, we may include a "Research Mode" connection. This is like a temporary sensor that helps *us* (the architects) understand if the blueprint is easy to build.

## Telemetry & "Research Mode"
In `aura-starter`, we prioritize learning how to improve the developer experience:

*   **What we track**: Anonymous usage patterns. "Did the builder successfully generate a new AIR?" "Did they hit an error trying to configure the API?"
*   **What we don't track**: PII (Personally Identifiable Information) of the developer's end-users, or specific sensitive content of their prompts.
*   **The Goal**: To run experiments (A/B testing) on the *template itself* so we can optimize the "Time to 'Hello World'" for every new developer.
