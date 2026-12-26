# Cataseek — Engineering Case Study

> Cataseek is a commercial product of **Gofenice Technologies**. This page is a high-level case study by **Anoop Muhammed**, who built it. It contains no source code, credentials or internal configuration.

[![Live Platform](https://img.shields.io/badge/Live_Platform-cataseek.com-00C853?style=flat-square&logo=googlechrome&logoColor=white)](https://cataseek.com)

---

## The problem

Many small and mid-sized online stores use the default search of their platform. It is often slow on large catalogs and fails when a shopper misspells a word, so the shopper leaves without finding a product the store actually sells.

**Cataseek** is a hosted search service for **PrestaShop** and **WooCommerce** stores. The store installs a plugin, its products are synced, and shoppers get fast, typo-tolerant results with filters.

---

## How it works

```mermaid
flowchart LR
    A[Store with Cataseek plugin] -- product changes --> B[Cataseek API]
    S[Shopper search box] -- search --> B
    M[Merchant console] --> B
    B --> D[(MariaDB: main record)]
    B --> E[(Meilisearch: search copy)]
```

- **MariaDB** holds the main record of accounts and products.
- **Meilisearch** holds a search copy that answers shopper queries quickly.
- **The plugins** send product changes as they happen, so the search stays up to date.

---

## Engineering decisions

**Keeping each store separate.** Every store has its own search index, and the server decides which one to use from the authenticated account, not from what the browser asks for.

**Update hooks instead of constant polling.** The plugins listen for product add, update and delete events and send only what changed. The first import runs in batches so a large catalog does not overload the store.

**Fair usage counting.** A shopper typing one word can trigger several requests. Cataseek is designed to count what a person actually searched for, not every keystroke.

**Billing that survives retries.** Subscriptions support multiple currencies. Payment notifications are verified and handled so that a repeated notification does not charge or credit twice.

---

## Technology

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, TypeScript, Express.js |
| **Search** | Meilisearch |
| **Database** | MariaDB |
| **Merchant console** | React, Vite |
| **Store plugins** | PHP: PrestaShop module, WooCommerce plugin |
| **Payments** | Razorpay subscriptions |

---

## My role

I built Cataseek from scratch at Gofenice Technologies, with product direction from the company and AI-assisted development. My work covered the API, search setup, store plugins, search widget, merchant console, billing and deployment.

---

## Contact

- **Email:** [anoopmuhammed995@gmail.com](mailto:anoopmuhammed995@gmail.com)
- **LinkedIn:** [linkedin.com/in/anoopmuhammed](https://linkedin.com/in/anoopmuhammed)
