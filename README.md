# Alex Koval (`@bittee`)

Building deterministic systems software in Rust, logistics optimization engines, and developer tooling.

### Featured Project — [PackOpt](https://packopt.xyz)
[![bittee/packopt-mcp MCP server](https://glama.ai/mcp/servers/bittee/packopt-mcp/badges/score.svg)](https://glama.ai/mcp/servers/bittee/packopt-mcp)
[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/bittee-packopt/badge)](https://www.skillsdirectory.com/skills/bittee-packopt)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/bittee/packopt-mcp)
[![Public APIs](https://img.shields.io/badge/publicapis.dev-Listed-111214)](https://publicapis.dev/resource/packopt/sswkmd6n)
[![Dev Resources](https://img.shields.io/badge/devresourc.es-Listed-111214)](https://devresourc.es)
[![SuperPublic](https://img.shields.io/badge/SuperPublic-Live-0F7652)](https://superpublic.org/tools/packopt)
[![LibHunt](https://img.shields.io/badge/LibHunt-4%2F4%20Live-111214)](https://www.libhunt.com/r/packopt-mcp)

Deterministic pure-Rust 3D cartonization, multi-carrier 2027 DIM-weight rating (UPS 50-lb AHS-Dim, FedEx, USPS Cubic, DHL, DPD, GLS, Royal Mail, InPost, Nova Poshta), GMA/EPAL Pallet Ti-Hi, 4×6 Zebra ZPL packing slips, and EU PPWR Art. 24 (`<=50%` empty-space) compliance — verified across **1,297,288 real-SKU orders (`972,681` full 3D solves in `17.68 s` on 16 vCPUs, `98 MB` peak RAM, `0` invariant failures)** — including all **98,644** unmodified Kaggle Olist orders (`375K–602K` orders/sec, `20–31 µs` p50) and **1,000,000** multi-item US baskets (`17.43%` / `$8.86M` net savings).

- **Live 3D Workbench & Calculators (no login):** https://packopt.xyz · https://packopt.xyz/calculators/ups-ahs-2027 · https://packopt.xyz/calculators/eu-ppwr
- **OpenAPI 3.1 & Benchmarks:** https://packopt.xyz/openapi.json · https://packopt.xyz/benchmarks/2027-parcel-cartonization
- **Self-Hosted Rust OEM ($1,500) / Full Buyout ($2,500):** https://packopt.xyz/acquire

### Open-Source PackOpt Repositories (MIT)
| Repository | What it does |
|---|---|
| [`bittee/packopt-mcp`](https://github.com/bittee/packopt-mcp) | 8-tool Streamable HTTP Remote MCP server & Agent Skill (`npx -y skills add bittee/packopt-mcp --skill packopt` · Skills Directory **Security Grade A 100/100** · Glama **Score B** · HOL **95/100 A** · 6 Awesome lists merged) |
| [`bittee/packopt-api-examples`](https://github.com/bittee/packopt-api-examples) | Zero-dependency `curl`, Python, Node.js, **Shopify CarrierService webhook**, **WooCommerce box-packer**, **3PL Big & Bulky / Amazon FBA custom-catalog**, **n8n workflow**, and Remote MCP starters |
| [`bittee/ups-2027-50lb-ahs-cliff-benchmark`](https://github.com/bittee/ups-2027-50lb-ahs-cliff-benchmark) | Zero-dependency Python CLI benchmarking Dec 21 UPS 50-lb AHS-Dim surcharge cliffs & right-sizing deltas |
| [`bittee/eu-ppwr-art24-empty-space-audit`](https://github.com/bittee/eu-ppwr-art24-empty-space-audit) | Zero-dependency Python CLI + **GitHub Action CI gate** for Regulation (EU) 2025/40 Art. 24 `<=50%` empty-space audits |

Contact: `support@packopt.xyz`
