# ACE — Agentic Commerce Exchange

**The open protocol that makes Latin American stores discoverable and purchasable by AI agents.**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v0.1--draft-orange.svg)](spec/v0.1.md)
[![Status](https://img.shields.io/badge/status-draft-yellow.svg)](spec/v0.1.md)

---

## What is ACE?

ACE (Agentic Commerce Exchange) is an open protocol that defines the standard interface between AI agents and digital commerce in Latin American markets.

When ChatGPT, Claude, or Perplexity want to buy something on behalf of a user, they need to speak a common language with the store. Global standards like ACP (Agentic Commerce Protocol) were designed for US/EU markets — they assume Stripe payments, English language, and technical teams capable of complex integrations.

ACE fills the gap for Latam:

| Dimension | ACP (global) | ACE |
|-----------|-------------|-----|
| Payments | Stripe, Apple Pay | MercadoPago, PIX, OXXO, bank transfer |
| Language | English | Spanish & Portuguese native |
| Installments | Not supported | Native (up to 12 installments) |
| Fiscal extensions | Not supported | AFIP (AR), Nota Fiscal (BR), CFDI (MX) |
| Adoption | Requires dev team | Plug & play via middleware |
| Registry | Not defined | Open registry at registry.ace-protocol.dev |

---

## The Four Layers

```
┌─────────────────────────────────────┐
│           AI AGENT                  │
│  (ChatGPT / Claude / Perplexity)   │
└──────────────┬──────────────────────┘
               │  ACE Request
               ▼
┌─────────────────────────────────────┐
│   LAYER 1: DISCOVERY                │
│   Merchant Manifest (ace.json)      │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│   LAYER 2: INTENT                   │
│   search / buy / check_stock /      │
│   check_order / cancel_order        │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│   LAYER 3: PAYMENT                  │
│   MercadoPago · PIX · OXXO ·       │
│   bank transfer · Modo              │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│   LAYER 4: VERIFICATION             │
│   Webhooks · HMAC-SHA256 · Events  │
└──────────────┬──────────────────────┘
               ▼
┌─────────────────────────────────────┐
│           STORE                     │
│  Tiendanube · VTEX · MercadoShops  │
└─────────────────────────────────────┘
```

---

## Quick Start

### For a store to become ACE-compliant

Publish an `ace.json` manifest at a well-known URL:

```
https://yourdomain.com/.well-known/ace.json
```

Or use [Condra](https://condra.app) — the ACE reference implementation — for plug & play onboarding in 2 minutes.

### For an AI agent to buy from an ACE store

```http
POST https://api.condra.app/agent/zapatillas-jones
Content-Type: application/json

{
  "ace_version": "0.1",
  "intent": "search",
  "session_id": "sess_abc123",
  "query": {
    "text": "black sneakers size 42",
    "language": "es-AR",
    "filters": { "in_stock_only": true }
  }
}
```

Response:
```json
{
  "ace_version": "0.1",
  "intent": "search",
  "status": "ok",
  "results": [...],
  "message": "Encontré 3 productos. ¿Cuál te interesa?"
}
```

---

## The Five Core Intents

| Intent | Description |
|--------|-------------|
| `search` | Find products by natural language query |
| `check_stock` | Verify stock for a specific variant |
| `buy` | Create a purchase order |
| `check_order` | Get order status and tracking |
| `cancel_order` | Cancel an order (optional in v0.1) |

---

## Country Extensions

ACE defines a namespace for country-specific requirements:

```json
{
  "extensions": {
    "ace:ar": {
      "invoice_type": "B",
      "installments": 6,
      "afip_online": true
    },
    "ace:br": {
      "cpf": "123.456.789-00",
      "nota_fiscal": true
    },
    "ace:mx": {
      "rfc": "XAXX010101000",
      "cfdi_use": "G03"
    }
  }
}
```

---

## Supported PSPs (v0.1)

| PSP | Countries | Type | ACE ID |
|-----|-----------|------|--------|
| MercadoPago | AR, BR, MX, CL, CO | Full PSP | `mercadopago` |
| PIX | BR | Instant transfer | `pix` |
| Bank transfer | AR | Bank transfer | `transferencia_bancaria` |
| OXXO Pay | MX | Cash point | `oxxo` |
| Khipu | CL | Bank redirect | `khipu` |
| Modo | AR | Digital wallet | `modo` |

---

## Specification

- **[Full Technical Spec — v0.1](spec/v0.1.md)**
- **[White Paper](docs/whitepaper.md)** — The case for ACE in Latin America
- **[Merchant Manifest Schema](schemas/merchant-manifest.json)**
- **[Intent Request/Response Schema](schemas/intent.json)**

---

## ACE Certification Levels

| Level | Name | Requirements |
|-------|------|-------------|
| 1 | Core | 4 core intents + ace.json + rate limiting |
| 2 | Regional | +2 local PSPs + native language + country extension |
| 3 | Enterprise | +webhooks + multi-country + 99.5% uptime |

---

## Roadmap

- **v0.1 (current)** — 5 core intents, 6 PSPs, 3 countries (AR, BR, MX)
- **v0.2 (Q4 2026)** — `negotiate_price` intent, 5 more countries, loyalty systems
- **v1.0 (Q2 2027)** — Stable spec, official SDKs, 1000+ certified merchants, ACP bidirectional compatibility

---

## Reference Implementation

**[Condra](https://condra.app)** is the ACE reference implementation. It enables any Tiendanube, VTEX, or MercadoShops store to become ACE-compliant in 2 minutes — no code required.

---

## Contributing

ACE is an open protocol. Contributions welcome:

1. Open an issue describing your use case
2. RFC process open to the community
3. Breaking changes require consensus from active implementors
4. Country extensions can be proposed by any contributor

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## License

Apache 2.0 — see [LICENSE](LICENSE)

---

*ACE v0.1 — Draft — June 2026*
*Condra — [condra.app](https://condra.app)*
*Repository: [github.com/condra-app/ace](https://github.com/condra-app/ace)*

---

*Built with love from Argentina — Ing Oscar Andres Argueyo*
