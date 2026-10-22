# Rebuilding Business Systems for a Print-on-Demand Service

English · [日本語](README.ja.md)

[Profile](https://github.com/marehaka/marehaka) · [AI Agent Workflows](https://github.com/marehaka/ai-agent-workflows) · [Case Study](case-study.md)

I am rebuilding the business systems of a print-on-demand service that produces and sells merchandise for artists. Since joining as a freelancer in September 2025, I have worked with AI agents on business analysis, the design and implementation of a catalog database and internal application, data migration, and business knowledge management.

**My Contribution:** Business analysis, database and order-management design and implementation, migration, team communication  
**Core Stack:** Next.js / TypeScript, PostgreSQL / Supabase  
**Integrations:** Shopify, WooCommerce, DHL, Brevo, Google Sheets / Drive  
**Legacy Systems:** Webflow, Airtable, Make.com

## The Challenge

The existing setup connected a Webflow front end and customer-management functions to Airtable, alongside Make.com automations, Google Drive, Sheets, and shop data. Records were duplicated, incomplete, or inconsistent. Many automations did not work as intended, and understanding and maintaining the system was difficult.

An As-Is analysis clarified these problems and their dependencies. In January 2026, I decided to build a new foundation and migrate to it rather than continue refactoring the existing structure. Day-to-day operations had to continue throughout that transition.

## My Approach

I divided the business into domains and clarified what the data meant, how work was actually done, and which information and functions were missing. I also researched service and supplier requirements to define the data model and business rules.

Alongside the new platform, I built automation to support B2C operations in the existing environment. As the internal application developed, I integrated and extended that automation. The design assumes human operators will review information, make decisions, and carry out the necessary actions through the application.

## What I Built

- **Catalog Database:** Reorganized artists, designs, base items, products, external products, and their relationships into a shared catalog database. It is designed to support internal operations and serve as the backend for a website intended to replace the Webflow front end.
- **Order Management:** Designed and implemented order management on top of that database, connecting orders from Shopify and WooCommerce to production instructions and shipping. It combines an order state machine, operator views, and Google Sheets output for suppliers.
- **Shipping and Tracking:** Researched shipping and customs requirements for Germany, the EU, and destinations outside the EU, including Switzerland and the USA. Integrated DHL label generation and tracking, shipment status management, and status-triggered email notifications through Brevo.
- **Business Knowledge:** Reconciled scattered, duplicated, and outdated documents, filled information gaps, and structured business knowledge in a domain-based wiki. It provides summaries and diagrams for people, with definitions and sources that agents can retrieve as needed.

## Current Work

As of October 2026, I am refining onboarding, image and production information, and shop data integration around operational needs. I am also developing authentication, permissions, APIs, and usage documentation so agents can access the internal application's functions.

The [Case Study](case-study.md) explains the problems, design decisions, implementation, and current work in more detail. Company and partner identities, customer data, and application source code remain private.
