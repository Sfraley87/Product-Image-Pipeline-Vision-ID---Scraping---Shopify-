# Product Image Pipeline
### Vision ID → Web Scraping → Background Removal → Shopify

![n8n](https://img.shields.io/badge/Built%20with-n8n-orange?style=flat-square)
![Claude Vision](https://img.shields.io/badge/Vision-Claude%203.5%20Sonnet-8A2BE2?style=flat-square)
![Photoroom](https://img.shields.io/badge/Images-Photoroom-FF6B6B?style=flat-square)
![Shopify](https://img.shields.io/badge/Commerce-Shopify-96BF48?style=flat-square)
![Trigger](https://img.shields.io/badge/Trigger-Webhook-blue?style=flat-square)

---

## Overview

Drop a product photo into this pipeline and it comes out the other end as a drafted Shopify listing — brand identified, title written, background removed, image uploaded, ready to publish.

The entire process is triggered by a single webhook POST with an image attached. No manual data entry. No product research. No image editing.

**Built for resellers, dropshippers, and e-commerce operators who list high volumes of products.**

---

## What It Does

1. **Receives a product image** via webhook (binary upload)
2. **Identifies the product** using Claude Vision — brand, product name, colorway, category, gender, and a confidence score
3. **Routes on confidence** — if the AI isn't ≥85% sure, it returns a low-confidence response instead of creating a bad listing
4. **Scrapes product details** from Google Shopping — description, sizing, specs
5. **Removes the background** via Photoroom API — clean white/transparent product shot
6. **Creates a draft product** in Shopify with the identified title
7. **Uploads the processed image** to the draft listing
8. **Returns a success response** to the caller

---

## Architecture

```
Webhook (POST /product-image-pipeline)
        │
        ▼
Step 1 — Vision ID           Claude 3.5 Sonnet — identifies brand, product, colorway,
                             category, gender → returns structured JSON + confidence score
        │
        ▼
Parse Vision JSON            Extracts structured fields from LLM response
        │
        ▼
Step 2 — Confidence Routing  Confidence ≥ 0.85 → continue
                             Confidence < 0.85  → return low-confidence response, stop
        │
        ▼
Step 3 — Web Scrape          Google Shopping search for product details
        │
        ▼
Extract Info                 Parses description, measurements, sizing from scrape
        │
        ▼
Step 4 — Background Removal  Photoroom API — segments product from background
        │
        ▼
Step 5 — Shopify Draft       Creates draft product: "{Brand} {Product} {Colorway}"
        │
        ▼
Shopify Image Upload         Attaches processed image to the draft listing
        │
        ▼
Final Webhook Response       Returns 200 + confirmation to caller
```

---

## Key Design Decisions

**Confidence threshold gating** — The pipeline won't create a Shopify listing if Claude's confidence is below 0.85. A bad listing is worse than no listing. This gate keeps the output clean without requiring human review on every item.

**Structured JSON from vision** — Claude is prompted to return a strict JSON schema with no preamble. Combined with a parsing node, this makes the vision output reliably machine-readable and composable with downstream nodes.

**Webhook-first architecture** — This pipeline is designed to be called programmatically — from a mobile app, a browser extension, a bulk upload tool, or another workflow. It's infrastructure, not a one-off script.

**Draft creation, not publish** — Shopify products are created as drafts, not live listings. Human review before publish is an intentional choice — the pipeline handles the 90%, humans handle the final call.

---

## Vision ID Output Schema

Claude returns this structure for every image:

```json
{
  "brand": "Nike",
  "product_name": "Air Force 1 Low",
  "colorway": "White/White",
  "category": "Sneakers",
  "gender": "Unisex",
  "confidence": 0.97
}
```

---

## Setup

### Prerequisites
- n8n instance
- Anthropic API key (Claude 3.5 Sonnet access)
- Photoroom API key
- Shopify store + API credentials

### Credentials Needed

| Credential | Node |
|------------|------|
| Anthropic API key | `Step 1 — Vision ID` (`x-api-key` header) |
| Photoroom API key | `Step 4 — Background Removal` (`x-api-key` header) |
| Shopify API | `Step 5 — Shopify Draft Creation`, `Shopify Image Upload` |

### Webhook Endpoint
After activating, your endpoint will be:
```
POST https://your-n8n-instance.com/webhook/product-image-pipeline
Content-Type: multipart/form-data
Body: image file (binary, field name: "data")
```

---

## Extending This

- **Bulk mode** — wrap in a loop to process a folder or S3 bucket of images in sequence
- **Pricing enrichment** — add a node to pull competitor pricing from Google Shopping before creating the draft
- **Auto-publish** — remove the draft flag if you trust the confidence threshold and want fully hands-off listing creation
- **Multi-platform** — swap or duplicate the Shopify nodes to push to WooCommerce, eBay, or Poshmark
- **Variant generation** — if the product has multiple colorways, trigger parallel runs for each

---

## About

Built by **Shaun** — AI Automation Architect at [Synelium](https://synelium.com)

Synelium designs and deploys AI-powered automation infrastructure for mid-market businesses. This pipeline was built for e-commerce operators who need to move fast on product listings without sacrificing data quality.

→ More projects: https://github.com/Sfraley87/ 
→ Connect: www.linkedin.com/in/shaun-fraley-41a0b9132


