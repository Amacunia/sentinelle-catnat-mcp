# Sentinelle catnat: French natural-disaster decrees MCP server

**MCP server and pay-per-call API for AI agents.** For any French commune, it returns the natural-disaster decrees (*arrêtés de catastrophe naturelle*, "CatNat") published in the Journal officiel, and tells whether the 30-day window to file a home-insurance claim is still open, with the exact deadline and the number of days left.

## Why it exists

In France, damage from floods, mudslides, drought subsidence (*sécheresse*, clay shrink-swell) and other natural perils is covered by home insurance only once the State publishes a CatNat decree in the Journal officiel. From that day, the policyholder has **30 days** to file a claim (art. L125-2 Code des assurances). Miss it and the insurer may refuse.

The decree lists hundreds of communes at once, and nobody tells the residents. Brokers, loss adjusters, property managers and notaries have to watch the Journal officiel themselves. This server does the watching and the date arithmetic: one call, up to 50 communes, every decree, every open deadline.

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://catnat.amacunia.fr/mcp`
- Service version: 0.6.6
- **Official MCP Registry:** `fr.amacunia/france-catnat-natural-disaster-claim-deadline`
- **Free sample:** https://catnat.amacunia.fr/v1/exemple
- **Docs for agents:** https://catnat.amacunia.fr/llms.txt and https://catnat.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

1 paid tool, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `catnat_example` | free | Free sample: real output for Marseille (13055) as of 2026-11-11, with two claim windows open. |
| `catnat_lookup` | 0.01 USDC (x402) | Use this when you need to know whether a natural disaster was officially recognized in a French commune and whether a home-insurance claim can still be filed. |

## Inputs

### `catnat_lookup`

| Argument | Required | Description |
|---|---|---|
| `communes` | yes | 1 to 50 INSEE commune codes, comma-separated (not postal codes): five ASCII digits, or 2A/2B and three digits for Corsica |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/catnat` | 0.01 USDC | French natural-disaster decrees (CatNat) and insurance claim deadline, by commune |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/catnat`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http sentinelle-catnat https://catnat.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://catnat.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "sentinelle-catnat": { "url": "https://catnat.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "sentinelle-catnat": { "type": "http", "url": "https://catnat.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PRIVATE_KEY=0x... uv run examples/pay_mcp.py 75056,13055
```
<!-- genere:fin -->

## Data and limits

- Source: GASPAR database of the French Ministry of Ecological Transition, read live through the Géorisques API (BRGM), under the Licence Ouverte 2.0 (Etalab). Data since 1982.
- Deadline rule: 30 days after publication in the Journal officiel, publication day excluded, extended to the next working day when it falls on a weekend or a public holiday (art. 641 and 642 Code de procédure civile). When readings differ by one day, the earliest date is returned.
- Mainland public holidays only: Alsace-Moselle extra holidays are not applied.
- Information only, not legal advice. The decree published in the Journal officiel prevails.

## Also listed on

- [PayAPI Market](https://payapi.market/api/sentinelle-catnat-fr): verified listing, with a settled paid call
- [data.gouv.fr reuse](https://www.data.gouv.fr/reuses/sentinelle-catnat-arretes-de-catastrophe-naturelle-et-delai-de-declaration-de-sinistre-pour-agents-ia)
- Coinbase x402 Bazaar
- Official MCP Registry: `fr.amacunia/france-catnat-natural-disaster-claim-deadline`

## About this repository

This repository holds the public documentation, the MCP Registry manifest ([`server.json`](server.json)) and client examples. The service itself runs at `catnat.amacunia.fr`. Issues and questions are welcome.

---

### En français

Serveur MCP et API payable à l'appel pour les agents IA : pour une commune française, les arrêtés de catastrophe naturelle parus au Journal officiel et le délai de trente jours pour déclarer un sinistre à son assureur, avec la date limite exacte et les jours restants. Un centime de dollar par appel (protocole x402, USDC sur Base), jusqu'à 50 communes. Présentation : https://catnat.amacunia.fr
