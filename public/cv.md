# Yasin Karadeniz

Full Stack Developer / Product Engineer

Interactive CV and portfolio of Yasin Karadeniz, a full-stack developer building production-grade systems across real-time software, AI products, automation, event technology, backend architecture and deployment.

## Contact

- Email: info@dotka.xyz
- Phone: +90 531 813 62 73
- LinkedIn: linkedin.com/in/yasinka
- GitHub: github.com/dotka

## Experience

### Co-Founder — remana.tech

- Date: Mar 2023 — Present
- Location: İstanbul, Türkiye · Remote
- Building SaaS products, automation platforms and business tools, including the live AI products Kalfa and AgentMagnify and open-source projects such as Remyral and ArtNet 2 USB. Responsible for product direction, full-stack development, system design and delivery.

### Full Stack Developer — GridStudio

- Date: Jun 2020 — Present
- Location: İstanbul, Türkiye · Remote
- Developing full-stack web applications, integrations and business systems with JavaScript-focused stacks including Meteor.js and modern frontend tools.

### Full Stack Developer — Bordo.io

- Date: Oct 2021 — Present
- Location: Samsun, Türkiye
- Building scalable and UI-heavy web applications with Svelte, MeteorJS and product-focused development workflows.

### Frontend Developer — Bordo.io

- Date: May 2020 — Feb 2022
- Location: Remote
- Developed frontend interfaces from Figma to production and worked on UI delivery pipelines.

### Sound & Lighting Design — Yankı Kumpanya

- Date: Oct 2017 — Present
- Location: Muğla, Türkiye
- Designing and operating sound and lighting systems for theatre productions, including DMX workflows, cue planning and live operation.

## Projects

### Relackout

- Type: Product / Stage Technology / Developer-led SaaS
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/relackout
- Relackout is a production-ready lighting control product focused on making DMX and Art-Net workflows simpler for theatres, venues and event operators. It reflects my developer identity clearly: realtime architecture, UI engineering, hardware integration and product delivery in one system.

Highlights:
- Production-ready product with real users and public positioning
- DMX512 and Art-Net based lighting control
- Scene, cue stack and live operation workflows
- Custom mixer layout with faders, buttons and groups
- Version 2.8: live effects calculated per DMX frame, a 3D stage view with trusses, LED strips and pixel matrices
- Command palette, fixture palettes, GDTF import/export and QLC+ import
- Built around simplicity, speed, low-latency control and practical stage usage

Stack: Electron, React, Three.js, Realtime, DMX, Art-Net, sACN, Product Engineering

### Relackout USB-DMX Hardware

- Type: Production Hardware / Developer-built Device
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/usb-dmx
- A physical USB-to-DMX hardware product developed for Relackout. This is not just a prototype direction: it represents hands-on production thinking across electronics, RS485/DMX communication, enclosure design, device usability and software compatibility.

Highlights:
- Physical USB-DMX device produced for Relackout ecosystem
- USB to RS485 / DMX communication layer
- 3D printed enclosure planning and hardware usability iteration
- Production-ready direction for stage and event operators
- Combines software engineering, physical device design and real-world testing

Stack: RS485, DMX, USB-DMX, 3D Printing, Hardware, Production

### ArtNet 2 USB

- Type: Open Source / Stage Technology / Desktop & CLI
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/artnet2usb
- ArtNet 2 USB is a free, focused bridge that receives Art-Net from any lighting software and pushes it out to USB DMX interfaces such as the Enttec DMX USB Pro and Open DMX / FTDI dongles. It ships as a desktop app and as a headless CLI that share the same routing engine and config file, so it runs just as well on a Raspberry Pi behind a truss as on a desk.

Highlights:
- Open source under MIT, no account required, works with consoles other than Relackout
- Passive Art-Net discovery plus ArtPoll node scanning, with a live 512-channel preview
- Visual routing table: universe → USB device, protocol and refresh rate
- Devices remembered by hardware identity, so routes survive replugging
- Headless CLI for Raspberry Pi and backstage servers; portable config
- Windows, macOS and Linux builds; README in 10 languages

Stack: Electron, TypeScript, Node.js, CLI, Art-Net, DMX, Open Source

### Relackout RDM

- Type: Open Source / Stage Technology / Desktop & CLI
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/relackout-rdm
- Relackout RDM uses RDM (ANSI E1.20) to talk back and forth with lighting fixtures over the DMX cable, so addressing a rig no longer means climbing a ladder. It finds every RDM device on a line, sets addresses and modes, and reads sensors and warnings over USB DMX interfaces and Art-Net nodes. It shares its RDM core with Relackout and ships as a desktop app and a command line tool.

Highlights:
- Open source under MIT, no account required
- Discovers RDM devices with model, mode, address and software version
- Addresses one fixture or many in sequence, with a preview and an address map that shows overlaps
- Reads temperatures, voltages, fan speeds, device and lamp hours, and warnings
- Supports DMX USB Pro, Open DMX / FTDI and Art-Net; every message can be inspected as raw bytes
- Identifies itself with Remana's own ESTA manufacturer ID (0x0368)
- Interface in 5 languages; CLI with JSON output and a demo rig for use without hardware

Stack: TypeScript, Electron, React, Node.js, CLI, RDM, DMX, Art-Net, Open Source

### Kalfa

- Type: Product / AI Studio / SaaS
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/kalfa
- Kalfa is a live, actively used AI workspace built for creative professionals working on theatre plays, screenplays, stories, poetry and lyrics. Instead of a stateless chatbot, it is a memory-aware studio that understands the whole work, explains the reasoning behind every suggestion and keeps the artist in control from first idea to production.

Highlights:
- Live product with active users and subscription + usage-based pricing
- Memory-aware AI that keeps context of the entire work, not single prompts
- Modules for writing support, dramaturgy analysis, lighting and stage design
- Creation Mode lets artists tune AI involvement from assistant to co-creator
- Decision Log records creative choices with their reasoning
- Contractual no-training guarantee on user content and GDPR compliance

Stack: AI, LLM Orchestration, SaaS, Multi-tenant, Product Engineering, UX

### AgentMagnify

- Type: Product / Developer Tooling / AI Agent Observability
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/agentmagnify
- AgentMagnify is a live, actively used platform that gives developers real visibility into AI coding agent work. It builds a replayable, append-only record of every project and separates what agents claim from what evidence — tests, builds, screenshots — actually supports, closing the trust gap between agent activity and real progress.

Highlights:
- Live product integrated with Claude Code, Codex, Cursor and any bash environment
- Reported / Roadmap / Verified metrics keep claims separate from evidence
- Replayable project history built on append-only events
- Independent verification pass that disputes claim–evidence contradictions
- Offline-first event queue and single-command install via npx
- Open-source (MIT) agent skill with free and paid SaaS tiers

Stack: AI Agents, Node.js, CLI, Event Sourcing, Observability, SaaS

### Remyral

- Type: Open Source / Developer Tooling / AI Agent Orchestration
- Year: 2026 — Present
- URL: https://cv.dotka.xyz/projects/remyral
- Remyral is a self-hosted control plane for coding agents, released as open source under Apache-2.0. One server runs the web console and API; workers on your own machines connect outbound to it and run Claude Code, Codex, Pi or OpenCode jobs in scoped, sandboxed workspaces. The console schedules work across the fleet, keeps a durable job history, asks a person for approval before sensitive actions and opens pull requests, deploys and reports from the results.

Highlights:
- Open source under Apache-2.0, self-hosted on a single Linux host with Docker
- Workers on Linux (including Raspberry Pi), macOS and Windows connect outbound over WSS
- Runs Claude Code, Codex, Pi and OpenCode through versioned runtime adapters in per-job sandboxes
- Chat-to-job drafts, phased plans and a workflow editor of agent steps and approvals
- Human approval before merges and deploys, with a durable job history and live activity log
- Fastify API, React console, PostgreSQL, Redis and a Zod-validated worker protocol

Stack: TypeScript, Fastify, React, PostgreSQL, Redis, AI Agents, Open Source

### Content Generator & Distributor

- Type: Automation / Publishing
- Year: 2025 — Present
- URL: https://cv.dotka.xyz/projects/content-generator
- A multi-tenant platform for generating, scheduling and distributing content to CMS targets such as WordPress and custom systems.

Highlights:
- Prompt and content workflow management
- Scheduled publishing jobs
- WordPress and CMS integrations
- Worker-based architecture for content operations

Stack: Meteor.js, Svelte, OpenAI, Jobs, CMS

### Library Management System

- Type: SaaS / Operations
- Year: 2025
- URL: https://cv.dotka.xyz/projects/library
- A practical library platform designed for smaller collections, including book tracking, borrowing workflows and visual shelf mapping ideas.

Highlights:
- Book lending and return workflows
- Global book metadata API integration
- Tenant-specific book codes
- Visual shelf / map concept for physical libraries

Stack: Meteor.js, Svelte, MongoDB, Multi-tenant

### Tickentra

- Type: Event / Ticketing Infrastructure
- Year: 2025
- URL: https://cv.dotka.xyz/projects/tickentra
- A ticketing infrastructure direction for event organizers, designed around event creation, ticket workflows, CRM-ready flows and integrations.

Highlights:
- Organizer-focused event management
- Ticket operation workflows
- CRM-ready backend structure
- Integration-friendly product architecture

Stack: Events, SaaS, CRM, Backend, UX

### Quiz Night Platform

- Type: Interactive Event Experience
- Year: 2024 — Present
- URL: https://cv.dotka.xyz/projects/quiz-night
- An interactive event system for quiz nights, focused on participation, real-time scoring and audience engagement.

Highlights:
- Live question flow
- Real-time scoring logic
- Audience participation experience
- Designed for social events and venues

Stack: Realtime, Events, UX, Game Flow

### Automation & Data Systems

- Type: Automation / Data
- Year: 2017 — Present
- URL: https://cv.dotka.xyz/projects/automation
- Long-running experience building custom automation systems, data collection pipelines, CRM flows and operational tools.

Highlights:
- Data collection and scraping pipelines
- Business process automation
- CRM and internal workflow tools
- Bot-based operational systems

Stack: Puppeteer, Node.js, Pipelines, Bots, CRM

## Skills & Tools

### Developer Core

High hands-on ability across product code, frontend, backend and realtime flows.

- JavaScript
- Node.js
- React
- Svelte
- SvelteKit
- Meteor.js
- REST APIs
- Realtime Systems
- Component UI
- Frontend Architecture

### AI & LLM Engineering

Shipping live AI products end to end: orchestration, agents, memory and observability.

- LLM Orchestration
- AI Agents
- Prompt / Context Engineering
- Memory-aware Systems
- OpenAI API
- Claude API
- Agent Observability
- Evidence & Verification Flows
- AI UX
- Usage-based Billing

### Backend & Data

Building systems that store, process, automate and expose data reliably.

- MongoDB
- PostgreSQL
- SQLite
- Job Queues
- Multi-tenant
- Auth Flows
- Integrations
- Scraping
- CRM Workflows
- CMS Integrations

### DevOps & Deployment

Comfortable taking products from code to running infrastructure.

- Docker
- Docker Compose
- Coolify
- Linux Server
- Nginx
- Traefik
- SSL / DNS
- CI/CD
- S3 / MinIO
- VPS Ops
- Log Debugging

### Product & Delivery

Know-how is not limited to code; I can shape, build, ship and operate products.

- Product Thinking
- System Architecture
- Figma to Product
- MVP Planning
- SaaS Structure
- User Workflows
- Technical Decisions
- Problem Solving
- Client Delivery
- Documentation

### Hardware / Event Tech

Practical production knowledge from theatre, lighting systems and physical devices.

- DMX512
- Art-Net
- USB-DMX
- RS485
- Stage Workflows
- Cue Planning
- Sound & Lighting
- 3D Enclosures
- Hardware Testing
- Live Event Systems
