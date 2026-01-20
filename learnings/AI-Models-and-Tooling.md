# Tooling & Models Strategy

## The Lineup
*   **Gemini 3 Flash**: The default driver. Fast.
*   **Gemini 3 Pro (High)**: The heavy hitter. I switch to this for detailed thought processes or technical blockers.
    *   *Feature*: The chat window allows seamless switching between models without losing context! :O
*   **Claude**: The Specialist.
    *   **Use Case**: When Gemini gets stuck (e.g., that time Gemini failed at deployment and Claude Opus solved it).
    *   **Limitation**: Cannot use the browser agent in Antigravity (yet).
    *   **Strategy**: Switch accounts or use Claude during rate-limit cool-downs.

## Environment Hacks
*   **Updates**: The agent *can* update the global environment (e.g., it updated my node version).
*   **Workaround**: If it can't see inside `.gitignore` (like `.env`), I start a terminal and print the file content to the terminal so it can "read" it. :)
