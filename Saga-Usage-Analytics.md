# Saga Usage Analytics

## Overview
Saga utilizes the **Aura Metrics** system to track product usage. While the core `@minnai/aura` library is designed to be "silent" (it collects signals but does not transmit them), Saga explicitly enables data transmission to our internal Minnai Firebase project.

## Relationship with Aura
*   **Infrastructure**: We rely on the [Aura Analytics Infrastructure](Aura-Analytics-Infra.md).
*   **Mechanism**: Saga "injects" the active tracking logic. It listens to Aura's signals (via Flux or Component Callbacks) and forwards them to our `analytics.logEvent` pipeline.
*   **Event Schema**: We strictly follow the unified [Event Schema](../docs/analytics/event_schema.md) to ensure data is comparable across our ecosystem.

## Note on Aura Starter
*This section belongs in a future Aura Starter Wiki but is documented here for context.*

The **Aura Starter** template operates on the same principle but with a different target:
*   It collects usage data using the same mechanics (Flux listeners).
*   By default, it is configured to send anonymous "Research Data" to a community stream.
*   Developers can override this to send data to their own projects.

This shared architecture allows us to benchmark Saga's UX against the baseline performance of the Starter kit.
