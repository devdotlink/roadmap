# dev.link roadmap

this is where i track what i'm working on and what's next.

dev.link is a free dev page. no subscriptions, no ads, no bs — from a dev, for devs.

it is invite only for now: [dev.link/invite](https://dev.link/invite)

## the map

🟢 done &nbsp; 🟡 partly done &nbsp; 🔵 next &nbsp; ⚪ someday

```mermaid
flowchart LR
  A["🔑 sign-in"]:::done --> P["👤 profiles"]:::done
  P --> L["🔗 links"]:::done
  P --> T["🎨 themes"]:::done
  P --> C["💻 curl support"]:::part
  P --> M["📝 markdown"]:::part
  L --> S["✂️ short links"]:::done
  L --> N["📊 stats"]:::done
  T --> O["📦 open source"]:::next
  C --> O
  M --> O
  O --> D["🌍 custom domains"]:::later
  D --> X["🔒 auto tls"]:::later

  classDef done fill:#1a7f37,stroke:#1a7f37,color:#ffffff
  classDef part fill:#d4a72c,stroke:#d4a72c,color:#1f2328
  classDef next fill:#0969da,stroke:#0969da,color:#ffffff
  classDef later fill:#6e7781,stroke:#6e7781,color:#ffffff
```

## the list

| | what | where it is |
|---|---|---|
| 🟢 | 🔑 sign-in | github or password, hardware keys as second step |
| 🟢 | 👤 profiles | dev.link/~username |
| 🟢 | 🔗 links | add, reorder, hide, remove |
| 🟢 | ✂️ short links | dev.link/+code |
| 🟢 | 🎨 themes | several to pick from |
| 🟢 | 📊 stats | no cookies, no tracking |
| 🟡 | 💻 curl support | works with `curl -H "Accept: text/plain" https://dev.link/~eido`, plain `curl` is missing |
| 🟡 | 📝 markdown profiles | works with `Accept: text/markdown`, writing in markdown is missing |
| 🔵 | 📦 open source | eventually |
| ⚪ | 🌍 custom domains | with dns verification, ~2028 |
| ⚪ | 🔒 auto tls | for custom domains, ~2028 |

## links

- [dev.link](https://dev.link)
- [request an invite](https://dev.link/invite)
- [status](https://status.dev.link)
- [~eido](https://dev.link/~eido)
