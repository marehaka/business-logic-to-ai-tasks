# Rebuilding Business Systems for a Print-on-Demand Service

## Case Study

[Project Overview](README.md) · English · [日本語](case-study.ja.md)

[Profile](https://github.com/marehaka/marehaka) · [AI Agent Workflows](https://github.com/marehaka/ai-agent-workflows)

This is an ongoing project to analyze a running legacy system and design and implement a new data foundation and internal application for a print-on-demand service that produces and sells merchandise for artists. I have been responsible for this work as a freelancer since September 2025.

The work extends beyond managing artists and products: it covers preparing products for sale and connecting shop orders to production, suppliers, and shipping. I worked on the new platform and data migration while keeping existing operations running and building automation to address immediate operational needs.

| Area | Details |
| --- | --- |
| My Contribution | Business analysis, requirements, database and order-management design, implementation and verification with AI agents, migration, team communication and coordination |
| Core Stack | Next.js / TypeScript, PostgreSQL / Supabase |
| Connected Services | Shopify, WooCommerce, DHL, Brevo, Google Sheets / Drive |
| Legacy Systems | Webflow (front end and customer management), Airtable, Make.com |
| Period | September 2025–present. Status described here is as of October 2026 |

## Workstreams

![Parallel work on business knowledge, the new platform, and existing operations, supported by AI-assisted development](assets/workstreams.svg)

The diagram shows how the work developed and how different activities overlapped. Business knowledge and development records were maintained throughout analysis, design, and implementation.

## 1. As-Is Analysis and Requirements

**Challenge**  
The existing environment connected Webflow's front end and customer-management functions to Airtable, with Make.com handling automation. Information was also spread across Google Drive, Sheets, Shopify, and other services. I first needed to establish where information lived and which processes depended on it. Data contained duplicates, gaps, inconsistent naming, incorrect values, and broken relationships, requiring work on both normalization and business rules. Many Make.com automations did not work as intended and were difficult to maintain. Operating rules were also poorly documented, so individual exceptions had to be understood.

**Analysis and Decisions**  
I investigated existing data, tools, and automated processes to map information sources and workflows. I also researched industry practices, service and supplier requirements, and relevant shipping and customs rules to identify missing information and functions.

Based on that analysis, I moved from trying to refactor the existing structure to designing and implementing a new foundation and migrating to it. The January 2026 decision reflected the data model's problems, the behavior and maintainability of the automations, and the need for a backend to support the future front end.

**Deliverables**  
I divided the business into domains and clarified their responsibilities, terminology, required information, and relationships between processes. This analysis informed the data model, application requirements, and wiki structure. Documents and diagrams made the findings available as shared references for subsequent development.

## 2. Catalog Database and Data Migration

**Challenge**  
Airtable was only one migration source. Information and files distributed across several services had to be mapped into a new structure. Unclear names, duplicates, missing information, and inconsistent relationships produced many exceptions.

**Design Decisions**  
I organized artists, designs, base items, the products assembled from them, and external products into entities and relationships that reflected the business logic. I distinguished artist onboarding from product onboarding and identified where each piece of information was needed. I then designed the data flows and schema for a shared catalog and built order management on top of that database.

The database is designed to support both the internal application and the backend of a website intended to replace the Webflow front end. The aim is to make catalog information available to internal operations and the front end from a common foundation.

**Implementation**  
I developed a PostgreSQL / Supabase database and operational views using Next.js / TypeScript. I also organized images and production files by purpose and relationship, resolving data problems encountered during migration so they could be used through the application.

Migration was an ongoing process of checking the meaning of source data against the new model and revising data handling or design where exceptions required it.

## 3. Order Management and B2C Workflow Integration

**Challenge**  
Orders, production, and shipping had to continue while the new platform was being built. Passing B2C orders to suppliers involved manual entry and copying between Google Sheets. Sheets accumulated by season and collection, with inconsistent identifiers, fields, and entry rules.

**Decisions**  
To improve daily work before the new platform was ready, I built automation within the legacy environment in parallel. For part of the B2C workflow, I connected supplier order-sheet output and DHL label generation to support ongoing operations.

**Integration**  
As the internal application developed, I integrated this automation into the new platform and rebuilt the API connections. I brought in orders from Shopify and WooCommerce, defined order states and permitted transitions in a state machine, and connected production, supplier instructions, and shipping in the application. DHL label generation and tracking, along with shipment-status notifications, also became part of this order-management workflow.

**What Changed**  
The work moved from copying order information into individual sheets to managing orders and their progress against a shared catalog database. Human-in-the-Loop operation is central: operators review information in the application and make decisions and carry out the necessary actions. Supplier Google Sheets remain an output of this workflow.

![B2C workflow connecting shop orders, order management, supplier instructions, DHL shipping and tracking, and Brevo notifications](assets/b2c-workflow.svg)

The diagram shows the main connections and the application's role after integration. It represents a workflow that includes human review and action.

## 4. Shipping Rules and DHL Integration

**Challenge**  
To ship within Germany and the EU, and to destinations outside the EU such as Switzerland and the USA, I needed to understand shipping-service requirements and customs processes. Destination and product weight affected the available options, so the work began with identifying the shipping cases the business needed and the data required to handle them.

**Research and Decisions**  
I researched carrier requirements and relevant shipping and customs rules, then organized the required cases into workflows. I added product information such as HS codes and country of origin to the data model so it could support shipping decisions and label generation.

**Implementation**  
For the shipping cases covered, I implemented service selection based on destination and weight, along with label generation. The application sends the required information to DHL's API and stores the resulting labels and shipment information.

I also integrated tracking information so operators can see where a parcel is and its shipment status. Status changes trigger email notifications through Brevo, connecting the progress after label generation back to order management.

**What Changed**  
This connected the research into shipping conditions with the data and application actions needed to fulfill orders. Domestic and international shipping, tracking, and notifications became part of order management, giving operators the information they need to act.

## 5. Business Knowledge as a Shared Reference

**Challenge**  
The team needed a shared reference for the business's structure and operations. Some essential information had never been recorded; existing documents included duplicates and outdated material. Knowledge was spread across individual experience and memory, local folders, and Google Drive, making it difficult to know what to consult and what was still current.

**Design**  
I organized knowledge by business domain and redefined company-specific terms and business logic. Information about artists, products, external products, supplier product codes, colors and SKUs, Shopify and other APIs, and shipping conditions was connected to the relevant business area.

**Deliverables**  
I structured this knowledge in a wiki as a shared reference, or Single Source of Truth. While the database holds business data and its relationships, the wiki explains their meaning, how they should be handled, and the reasoning behind decisions. This makes company-specific knowledge a structured asset for both the team and agents.

**Human and Agent Use**  
I prepared summaries and diagrams to help people understand the essentials, alongside a structure through which agents can reach detailed definitions and sources. The aim is to let people consult an agent for detail without requiring everyone to read the entire documentation collection.

## 6. Project Evolution

| Period | Main Development |
| --- | --- |
| September–December 2025 | As-Is analysis, locating information and gaps, organizing business domains, requirements, and knowledge |
| January 2026 | Decided, based on the As-Is analysis, to move from refactoring the existing structure to building and migrating to a new foundation |
| February 2026 | Began implementation of the new application |
| March 2026 onward | Began data migration to the new platform; continued addressing exceptions and inconsistencies |
| April–June 2026 | Developed product and production data models and operational views, expanded the wiki, and maintained B2C automation while integrating order intake and workflows and developing shipping functions |
| July–August 2026 | Extended order management across multiple order channels; continued revising color and SKU design and addressing inconsistencies in order and shipping states and legacy data |
| September 2026 | Focused on onboarding, images and print data, and alignment with Shopify product information; revised priorities and prepared procedures and questions for team discussion |
| October 2026 | Revisited image categories and relationships to products and variants; developed authentication, permissions, APIs, and documentation for agent access to the internal application |

These periods indicate areas of emphasis, rather than when each design first appeared. Development, migration, and operational adjustments overlapped. Legacy B2C automation ran alongside platform development before being integrated and extended. Changing requirements and priorities also meant revisiting earlier designs. Analysis, knowledge updates, and development records continued throughout.

## 7. My Contribution and AI-Assisted Development

AI-assisted development has been part of the project from the beginning. I work to understand the business, evaluate and choose between database, workflow, and application designs, and implement and verify them with AI agents. I also explain the work to the team and coordinate adjustments to operational needs.

Alongside this, I have built an environment in which agents can retrieve the information they need when they need it and assemble context for the task. I structure work records, decisions and their reasoning, open questions, lessons, reusable methods, and mistakes to avoid in a form that machines can use. SQLite-based knowledge retrieval helps agents locate relevant records and the history of a discussion.

The business wiki shares company-specific logic; these development records preserve decisions and experience for continued use. Orchestration, knowledge and context management, and harness design are covered in [Building and Running AI Agent Workflows](https://github.com/marehaka/ai-agent-workflows). The detailed case study and new examples are being revised.

## 8. Current Focus

As of October 2026, I am extending the platform around actual operational needs. Artist and product onboarding, image and production information, and shop data integration continue to require clarification of information and relationships, coordination with the team's procedures, and corresponding design and implementation work.

A further focus is enabling the team to use agents to read and operate on business data. I am developing authentication, permissions, APIs, and usage documentation so agents can access the internal application's functions. The aim is to connect access to business knowledge with the ability to perform actions in the application.
