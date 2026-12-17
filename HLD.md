# High-level design: failed delivery alerts

A generic design for catching delivery problems before they become returns.

## Generic pattern

```mermaid
flowchart LR
  A["Schedule"] --> B["Open shipments"] --> C["Ask courier for status"] --> D{"Problem?"}
  D -->|"Yes, new"| E["Alert customer and team"]
  D -->|"No"| F["Skip"]
```

## System context

```mermaid
flowchart LR
  Shop["Shopify"] --> Flow["Alert workflow"]
  Courier["Courier tracking"] --> Flow
  Flow --> WA["WhatsApp Business API"]
  Flow --> TG["Telegram"]
```

## Flow

```mermaid
flowchart TD
  A["Schedule or manual request"] --> B["Fetch recent shipped orders"]
  B --> C{"Eligible and undelivered?"}
  C -->|"No"| X["Skip"]
  C -->|"Yes"| D["Check courier status and history"]
  D --> E{"New problem?"}
  E -->|"No"| X
  E -->|"Yes"| F["Prepare alert with pickup details"]
  F --> G{"Live mode?"}
  G -->|"No"| H["Preview to staff"]
  G -->|"Yes"| I["Message the customer"]
  I -->|"Sent"| J["Report and add to chat history"]
  I -->|"Failed"| K["Ask staff to call"]
```

## Design decisions

- **Alert once:** each shipment is marked after its alert.
- **Tolerant:** a failed courier lookup does not stop the run.
- **Fallback to a person** when the message cannot be sent.
