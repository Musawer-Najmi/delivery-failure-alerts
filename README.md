# Delivery failure alerts

General overview of an n8n automation built for a made-to-order fashion retailer. Workflow files and business details are private.

**[High-level design and flow diagrams](HLD.md)**

## The commercial task

A failed delivery that nobody notices becomes a return and a lost sale.

## What the automation does

- Checks open shipments on a schedule
- Spots delivery problems
- Tells the customer which courier branch to contact

## Where people stay in control

The team gets a Telegram card for each case.

## Tools

n8n, courier tracking, Shopify, WhatsApp Business API, Telegram

---
Part of [my AI Forward Deployed Engineer profile](https://github.com/Musawer-Najmi).
