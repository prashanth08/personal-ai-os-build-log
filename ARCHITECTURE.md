# Architecture

```mermaid
flowchart TD
  P[Prashanth — decisions & approvals] --> C[Chief of Staff Agent]
  C --> A[AI Infra Lead]
  C --> I[Investments & Finance Lead]
  C --> H[Health & Nature Lead]
  C --> R[Research Lead]
  C --> B[Brain Keeper]
  C --> U[Build-in-Public Lead]
  A & I & H & R --> K[(Second Brain — git)]
  B --> K
  K --> C
  C --> W[Whiteboard — lanes, deadlines, decisions]
  C --> D[Daily brief & alerts]
```
Layers: interface (voice/chat/whiteboard) · orchestration (chief + leads) · memory (second brain) · governance (approval gates, verification) · cadence (daily/weekly schedules).
