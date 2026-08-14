<!-- GENERATED FROM SANITIZED PRIVATE ICM SOURCE. DO NOT EDIT DIRECTLY. -->

# AI Portability

**Design goal:** vendor-neutral repository architecture. This is designed for model/tool portability; it does not claim every model has been tested.

```mermaid
flowchart TD
    ICM[ICM Repository] --> Codex[Codex]
    ICM --> Claude[Claude]
    ICM --> Copilot[Copilot / Gemini]
    ICM --> Local[Local LLM]
    Codex --> Shared[Same structured context]
    Claude --> Shared
    Copilot --> Shared
    Local --> Shared
    Shared --> Knowledge[Architecture / manifests / automation / documentation / troubleshooting]
```

No operational infrastructure knowledge should exist exclusively in model memory or a vendor-specific agent configuration. Thin adapters describe reading order and safety behavior; they never duplicate unique environment state.
