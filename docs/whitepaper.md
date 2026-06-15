# ACE White Paper
## Agentic Commerce Exchange — The Open Protocol for Latin American AI Commerce

**Condra · v0.1 · June 2026**
**github.com/condra-app/ace · Apache 2.0**

---

## Executive Summary

> AI agents already buy. Latin American stores don't exist for them. ACE closes that gap.

Latin American e-commerce moves over $200 billion annually and hosts millions of SMBs on platforms like Tiendanube, Nuvemshop, and WooCommerce. Yet when an AI agent tries to purchase on behalf of a user, those stores are completely invisible.

Global agentic commerce protocols — ACP, GPT Actions, MCP — assume Anglo-Saxon payment infrastructure (Stripe, Apple Pay), the English language, and technical teams capable of complex integrations. No Latin American SMB has those resources.

ACE is the answer: an open protocol, designed specifically for Latam, that allows any store to be discovered and used by AI agents in minutes — without code, with native support for MercadoPago, PIX, bank transfers, and installment payments.

**Key points:**
- Why Latin American e-commerce is structurally excluded from the AI agent ecosystem
- How ACE defines a four-layer protocol: Discovery, Intent, Payment, Verification
- How ACE differs from ACP and can coexist with global standards
- The plug & play adoption model that eliminates the technical barrier for SMBs
- Roadmap from v0.1 to v1.0 and the open contribution process

---

## 1. The Problem

### 1.1 The Agentic Commerce Revolution

In 2025, AI agents stopped being conversational assistants and became economic actors. ChatGPT with GPT Actions, Claude with MCP, and an emerging generation of autonomous agents demonstrated the ability to search for products, compare prices, select variants, and complete payment transactions without direct human intervention.

Adobe reported that AI traffic to e-commerce platforms multiplied fifty-fold during the 2025 holiday season. Gartner projects that by 2028, 15% of online purchase decisions in developed markets will be executed fully or partially by AI agents.

This transformation is comparable to the mobile e-commerce revolution in 2010: companies that adapted their interfaces to smartphones captured market share disproportionately. Those that didn't ceased to exist.

### 1.2 The Structural Gap in Latam

The problem for Latin American e-commerce is not technological — it's about standards. The protocols that enable agentic commerce assume three conditions that are not met in the region:

| Condition assumed by global standards | Reality in Latam |
|--------------------------------------|-----------------|
| Stripe or Apple Pay payments | MercadoPago, PIX, bank transfer, OXXO, installments |
| Implementation by technical team | SMBs without their own developers |
| English documentation | Predominantly Spanish and Portuguese-speaking market |
| Catalogs in USD | ARS, BRL, MXN, CLP, COP with high volatility |
| Simplified billing | AFIP (AR), Nota Fiscal (BR), CFDI (MX) with specific requirements |

The result: more than 300,000 active stores on Tiendanube and Nuvemshop — and millions more on regional WooCommerce — are completely invisible to AI agents. Not because their technology is inadequate, but because no standard speaks their language.

### 1.3 The Cost of Invisibility

An AI agent that cannot interact with a store doesn't ignore it — it simply doesn't know it exists. In the emerging agentic commerce ecosystem, visibility for agents becomes the modern equivalent of SEO: whoever is not indexed, doesn't sell.

> Latin American SMBs have until 2027 to become agent-ready. After that date, global protocols will have consolidated their adoption and the cost of adaptation will be orders of magnitude greater.

---

## 2. The State of the Art

### 2.1 ACP — Agentic Commerce Protocol

Developed jointly by Anthropic, Stripe, and Shopify, ACP is the most advanced standard for agentic commerce globally. It defines how an agent can discover merchants, express purchase intentions, and complete transactions autonomously.

ACP is a solid, well-designed protocol. Its limitations for Latam are not design flaws — they are logical consequences of being built for the Anglo-Saxon market:
- No support for local PSPs (MercadoPago, PIX, Khipu, OXXO)
- No abstraction of installments or deferred payments
- No native localization in Spanish or Portuguese
- Implementation requires specialized technical team
- No mechanisms for regional fiscal extensions

### 2.2 MCP — Model Context Protocol

Model Context Protocol, also from Anthropic, defines how language models connect to external tools and data sources. It is a general-purpose protocol, not specific to commerce, that serves as infrastructure on which specific solutions can be built.

ACE is compatible with MCP: an ACE implementation can be exposed as an MCP server, allowing Claude to use it natively. This interoperability is intentional.

### 2.3 GPT Actions (OpenAPI)

OpenAI allows any API documented with an OpenAPI 3.x spec to be used by ChatGPT as an action. This is the most technically accessible integration path, but requires each merchant to generate and maintain their own spec — which is not viable for an SMB without a technical team.

ACE solves this: the middleware automatically generates a valid OpenAPI spec per store, which can be consumed by ChatGPT without any action from the merchant.

### 2.4 Comparison

| Dimension | ACP | MCP | GPT Actions | ACE |
|-----------|-----|-----|-------------|-----|
| Purpose | Global commerce | General | General | Latam commerce |
| Latam local payments | ✗ | ✗ | ✗ | ✓ |
| Plug & play without code | ✗ | ✗ | ✗ | ✓ |
| Spanish / Portuguese native | ✗ | Partial | Partial | ✓ |
| Installments | ✗ | ✗ | ✗ | ✓ |
| Fiscal extensions | ✗ | ✗ | ✗ | ✓ |
| Open source | ✓ | ✓ | ✗ | ✓ |
| Compatible with others | — | — | — | ✓ (all) |

---

## 3. The ACE Proposal

### 3.1 Design Principles

ACE was not designed to be the most sophisticated protocol. It was designed to be the one most Latin American SMBs can adopt. That implies five non-negotiable principles:

| Principle | Implication |
|-----------|-------------|
| Simplicity over completeness | A merchant can be ACE-compliant without writing code |
| Localization as first-class citizen | Language, currency, and PSP are mandatory fields, not optional |
| Upward interoperability | ACE can be exposed as ACP or GPT Actions without changes to the core |
| Regional extensibility | Namespace ace:ar, ace:br, ace:mx for local particularities |
| Open protocol, optional infrastructure | The protocol is free; value-added services are optional |

### 3.2 Four-Layer Architecture

ACE defines four independent layers. Each layer can be implemented autonomously, allowing gradual adoption:

**Layer 1 — Discovery**
How does an agent know a store exists and what it can do?
The Merchant Manifest (ace.json) published at a canonical URL answers this.

**Layer 2 — Intent**
How does the agent communicate its action intention?
The Intent object standardizes search, check_stock, buy, check_order, and cancel_order.

**Layer 3 — Payment**
How is payment processed with local means autonomously?
Unified abstraction of MercadoPago, PIX, bank transfer, OXXO, Khipu, and Modo.

**Layer 4 — Verification**
How does the agent confirm the transaction was processed correctly?
Standard webhooks with HMAC-SHA256 signature for order lifecycle events.

### 3.3 The Merchant Manifest

The most important component of ACE is the Merchant Manifest: a JSON file that any store publishes at a canonical URL to announce itself to the agent ecosystem. It is the equivalent of robots.txt for web crawlers, but for buying agents.

A merchant publishes their manifest at `https://{domain}/.well-known/ace.json` and declares their capabilities, payment methods, languages, and agent endpoint. From that moment, any ACE-compatible agent can discover the store and operate in it.

### 3.4 The Plug & Play Adoption Model

The central innovation of ACE is not technical — it's in the adoption model. The protocol was designed assuming that most of its end users (merchants) will never read the technical spec.

The adoption flow for a merchant:
1. Connect their Tiendanube with OAuth (2 minutes)
2. The middleware automatically generates their Merchant Manifest
3. The middleware registers the manifest in the ACE Registry
4. The merchant receives a link to share with their customers
5. Their buyers can use ChatGPT or Claude to buy

The merchant never interacts with JSON, APIs, or protocols. That complexity lives entirely in the middleware.

---

## 4. Use Cases

### 4.1 Direct Purchase via ChatGPT

María has a footwear store on Tiendanube and is connected to ACE via Condra. She shares with her customers the link condra.app/shop/calzado-maria.

Juan, one of her customers, opens the link, clicks "Open in ChatGPT" and writes: "I want black sneakers size 42, under $30,000." ChatGPT calls the store's ACE endpoint, searches for products, verifies stock, creates the order, and returns a MercadoPago link. Juan pays. The order appears in María's Tiendanube panel.

Neither of them knew ACE existed.

### 4.2 Personal Shopping Agent

Carlos uses a personal AI agent that manages his recurring shopping list. The agent has access to the ACE Registry and can discover certified stores by category. Every week, without Carlos indicating it, the agent reviews stock of his usual products in stores he has already used, detects when something is about to run out, and places the order automatically.

### 4.3 Enterprise Marketplace

A commerce platform (Tiendanube, Shopify Latam) implements native ACE support for all its merchants. Automatically, all their merchants become visible in the ACE Registry. Agent developers can build shopping experiences on that directory without custom integration per store.

---

## 5. Payments — The Central Differentiator

### 5.1 Why Payments Are the Critical Node

An agentic commerce protocol that cannot complete a payment is, in practice, a search protocol. Payment is where intention becomes transaction, and where global standards completely fail for Latam.

The Latin American peculiarity is not just which PSP is used — it's how payment is structured. Interest-free installments, massive wallet usage, cash payments at collection points (OXXO in Mexico, Pago Fácil in Argentina), and partial banking of the population are structural characteristics of the market that have no equivalent in the global north.

### 5.2 PSPs Supported in ACE v0.1

| PSP | Countries | Type | Installments | ACE ID |
|-----|-----------|------|------------|--------|
| MercadoPago | AR, BR, MX, CL, CO | Full PSP | Up to 12 | `mercadopago` |
| PIX | BR | Instant transfer | No | `pix` |
| Bank transfer | AR | Bank transfer | No | `transferencia_bancaria` |
| OXXO Pay | MX | Cash at collection point | No | `oxxo` |
| Khipu | CL | Bank redirect | No | `khipu` |
| Modo | AR | Digital wallet | No | `modo` |

### 5.3 The Abstraction Model

ACE defines a unified interface for all PSPs. The agent never interacts directly with MercadoPago nor knows the details of the PIX API. It always speaks ACE, and the middleware translates.

> The PSP abstraction is ACE's most important defense mechanism against obsolescence. The Latin American payment ecosystem changes faster than any protocol can update.

---

## 6. Regional Extensions

### 6.1 The Problem with Uniformity

One of the most common mistakes in regional protocol design is treating Latam as a homogeneous market. Argentina and Brazil, the two largest markets, have radically different fiscal, cultural, and payment systems.

ACE solves this with a country extension mechanism that allows adding country-specific information without breaking compatibility.

### 6.2 ace:ar — Argentina
- CUIT/CUIL of the buyer for invoicing
- Fiscal receipt type (A, B, C)
- Number of installments and amount per installment
- AFIP online system integration

### 6.3 ace:br — Brazil
- CPF (individual) or CNPJ (company)
- Buyer's PIX key for instant payments
- Nota Fiscal Eletrônica (NF-e)
- Person type: individual or company

### 6.4 ace:mx — Mexico
- RFC of the buyer
- CFDI use (G01, G03, etc.)
- OXXO reference for point-of-sale payment

---

## 7. Adoption and Certification

### 7.1 ACE Certification Model

| Level | Name | Requirements | Audience |
|-------|------|-------------|----------|
| 1 | Core | 4 core intents + ace.json + rate limiting | Any merchant or middleware |
| 2 | Regional | +2 local PSPs + native language + country extension | Regional e-commerce platforms |
| 3 | Enterprise | +complete webhooks + multi-country + 99.5% uptime | Large platforms and PSPs |

### 7.2 The ACE Registry

The Registry is a centralized, open directory of certified ACE merchants. Any AI agent can query the registry to discover stores by country, category, language, or payment method — without needing to know the URL of any store in advance.

### 7.3 Adoption Strategy

1. **Phase 1:** Middleware (Condra) implements ACE as reference implementation with first stores
2. **Phase 2:** Open source publication of spec and documentation for other middlewares to implement
3. **Phase 3:** Invitation to platforms (Tiendanube, Shopify Latam) for native adoption
4. **Phase 4:** Adoption by PSPs like MercadoPago for native ACE flow support

---

## 8. Roadmap

| Version | Period | Key Milestones |
|---------|--------|----------------|
| v0.1 — Draft | Jun 2026 | 5 core intents · 6 PSPs · 3 countries (AR, BR, MX) · Country extensions |
| v0.2 | Q4 2026 | `negotiate_price` intent · Multi-item discounts · 5 more countries (CL, CO, PE, UY, EC) |
| v1.0 — Stable | Q2 2027 | Stable spec · Official SDKs (Python, JS, PHP) · 1,000+ certified merchants · ACP bidirectional compatibility |

---

## 9. How to Contribute

**For e-commerce platforms:** Implement native ACE support for your merchants. See [CONTRIBUTING.md](../CONTRIBUTING.md).

**For PSPs:** Provide API documentation, sandbox environment, and interface stability commitment.

**For developers:** SDKs in additional languages, country extensions, new PSPs, testing tools.

**For academics and researchers:** ACE is a case study in protocol design for emerging markets. Citations welcome. Contact: research@condra.app

---

## 10. Conclusion

Agentic commerce is not a future trend — it's an ongoing transformation. AI agents already buy. The question is not whether Latin American commerce needs to adapt, but when and at what cost.

ACE proposes that this adaptation should not require each SMB to hire a developer team, understand technical protocols, or migrate their payment infrastructure. It should be as simple as connecting their Tiendanube in two minutes.

The protocol is available today, it's open, it's free, and it has a functional reference implementation. Adoption depends on collaboration from platforms, PSPs, developers, and the community.

> The goal of ACE is that by 2027, any store in Argentina, Brazil, or Mexico will be as purchasable by an AI agent as it is today by a human. That requires an open standard that no one owns and everyone can use.

---

**Official repository:** github.com/condra-app/ace
**Technical specification:** github.com/condra-app/ace/blob/main/spec/v0.1.md
**Merchant registry:** registry.ace-protocol.dev
**Reference implementation:** condra.app
**Contact:** hello@condra.app

*ACE v0.1 — Draft — June 2026*
*Condra — Apache 2.0*

---

*Built with love from Argentina — Ing Oscar Andres Argueyo*
